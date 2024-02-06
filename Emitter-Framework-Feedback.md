There are some of the issues that the orchestrating emitter has with the current emitter framework.

### Orchtestrating Emitter

`typespec-python-server` is the orchestrating emitter in this repo. It needs to be able to do the following things:

1. Control the sequence in which emitters are run.
2. Dynamically load emitters, validate that they conform to a specific interface (model or operation) and interact with them accordingly

I can absolutely do the first thing. However, I could not find a way to easily do the second thing and opted, for now, to simply hard-code the two emitters (`PydanticEmitter` for models and `FlaskEmitter` for operations) to make progress. The second requirement is important so that we can allow third parties to write their custom model or operation emitter and have it "just work" with the orchestrating emitter. Restricting the server emitter to a short list of known partial emitters would be less valuable to the community and result in more demands of us to implement model framework X or webapp framework Y.

### Need for DeclarationManager

The API for declarations in the current emitter framework is:
```tsp
this.result.declaration(name, code);
```

There were several issues that had to be worked around because of this. Ultimately, a `DeclarationManager` class was created to try and group these workarounds together.

1. Difficult to omit declarations or declare something by name only
2. Difficult to know if a particular thing has already been declared
3. Unable to declare things that need to be emitted later

#### 1. Omitting Declarations

I need to declare something so that the rest of the internal type resolution logic knows it exists but otherwise do not want to emit it. For example, this would happen in the operations emitter. The operations obviously can have references to TypeSpec models, but I don't want the operations emitter emitting any models, but they need to declare them or the type resolution wouldn't work (the signature ends up filled with blanks where type names should be).

The declaration API requires you to provide code. Providing empty string seems to suffice in simple cases--no code get emitted. However, then later logic would say "if nothing should be emitted, then don't bother emitting this file" which relied on the count of declarations (`sourceFile.globalScope.declarations.length`). This was intended to count the number of declarations that would be _emitted_ but it also counts these "invisible" declarations. I had to start setting a `meta["omit"]` property on the declaration to filter these out.

#### 2. Knowing if something had already been declared

This came up when handling `modelInstantiation` (aka templates). When this comes up, I need to know if the model being instantiated has already been declared or not. If it has, I can just return its name, but if it has not, I need to return the name in double quotes (Python's forward reference syntax) and _also_ keep track that I need to emit a class for this instantiated model. See item 3.

#### 3. Declaring things that need to be emitted later

Consider the following TypeSpec:
```
model My<T> {
  val: T;
}

model Foo {
  myStr: My<string>;
}
```

When this is emitted via the emitter framework, nothing is ever called for the declaration of `My<T>`. What happens is you get the following calls:
- modelDeclaration on Foo
- modelProperties on Foo
- modelPropertyLiteral on Foo.myStr
- emitTypeReference on Foo.myStr
- modelInstantiation on My<string>

Overall, what I need to do is create a class called MyString and return its name here. But this is my only chance to output something, and given that I'm in the middle of emitting Foo, what I have to return here is the name, `MyString`. But now I need some way to know that I need to emit the actual class definition for `MyString` and there's no way to do that with the emitter framework. If I try to do it here, it would produce gibberish. 

```python
class Foo(BaseModel):
  prop: class MyString(BaseModel)
    prop: str
```

This is definitely not syntactically valid Python! Instead, I take the `Model` object (or `Scalar` since they can also be templated) and I add it to the DeclarationManager as a "deferred declaration" and then later on (when creating the source file) I iterate through the deferred declarations and ensure a class block is output for them. They exist entirely outside of the emitter framework's declarations model.

### Need for ImportManager

While the `SourceFile<T>` type has an `imports` map, I found this inadequate for my purposes and ended up implementing an `ImportManager` to handle my scenarios. The issues I ran into included:

1. `SourceFile.imports` is a map and not a set
2. No way to add metadata to imports

#### 1. Map versus Set

The way I use imports is when I'm emitting declarations, for certain types I add it to imports. For example:
```ts
if (isOptional) {
  this.imports.add("typing", "Optional");
  builder.push(code`Optional[`);
}
```
With imports being a list, this would result in the following Python code, assuming there are three optional references in a file:
```python
from typing import Optional, Optional, Optional
```

I made the `ImportManager` work with sets, so that I don't have to proactively check to ensure I'm not adding a duplicate and so that calling `add` three times only results in a single output:
```python
from typing import Optional
```

#### 2. No way to add metadata

The emitter framework did a good job identifying circular references. If simply emitted, they result in circular import errors in Python. Fortunately, there's a pattern in Python that avoids these import errors and the emitter framework provides a hook when a circular reference is encountered. Unfortunatley... the imports map is just a map of strings. I can't add any metadata to it to say "when you render this, render it the special way to avoid circular imports". With emitter framework declarations I could because they have a `meta` property, which is clunky, but at least is possible. With imports, it's just not possible, and as a result I needed an `ImportManager` to keep track of these "deferred imports".

### Need to Emit to Multiple Files

When outputting operations, I need to output two classes to two different files: the public interface method which is decorated with the Flask-specific route info, and the private implementation stub that the interface calls into. This was, as far as I can tell, impossible with the emitter framework unless I created a whole other emitter to emit the implementation stubs (which I did not pursue because it seemed ridiculous).

What I ended up having to do is create a workaround where I stored a map of operation keys to an interface that included both the code for the interface method and the implementation method.

For example:
```python
# interface method in operations.py
def my_foo(name: str) -> str:
  return _my_foo(name)

# implementation method in _operations.py
def _my_foo(name: str) -> str:
  # TODO: implement this
  raise NotImplementedError("Implement _my_foo")
```

The `operationDeclaration` method will only be called once for `myFoo` regardless of how many times I call `emitProgram`, so what I did is call two helper methods, one returning a `StringBuilder` of the interface method and one returning a `StringBuilder` of the implementation. I store them both in this map for later and return the interface declaration with the interface code. Later on, outside the normal `writeOutput` process, I manually retrieve all those implementations and construct that file.

More generally, to properly emit Python I need the ability to write to multiple source files. Examples:
- A model declaration needs to be written to `models.py` but also needs to be written to `__init__.py`
- An operation declaration needs to be written to `operations.py`, `_operations.py` and `__init__.py`

But each declaration can have only one context that either points to a parent namespace (more on that later) or a _single_ source file. For my emitters, the more substantial source files were `models.py` for Pydantic and `operations.py` for Flask, so I leveraged the emitter framework for those, stored a bunch of ugly metadata in workarounds and then manually constructed `__init__.py` and `_operations.py` after-the-fact and very much outside the emitter framework.

It seems like it would be an improvement for the context to have potentially several source files and you can choose which one is relevant. In that way, when `operationDeclaration` is called, I can emit the right code to all three files instead of having to hack together two of the files later on.

#### Emitter Framework Scoping

Eventually I got this working, but in Python, we treat TypeSpec namespaces as Python subpackages. This essentially means that for each namespace in the TypeSpec type graph, there is a folder in Python that has an `__init__.py` file and other files (like `models.py` and/or `operations.py`). The emitter framework has a scope that can either be a `SourceFileScope` or a `NamespaceScope`. I tried to match the TypeSpec namespaces to these `NamespaceScope`s and it went horribly because at the end of the day, these namespaces ultimately have to point to one single SourceFile, and of course in Python each Namespace level needed its own source file. That was eventually resolved by implementing `namespaceContext` and abandoning any usage of `NamespaceScope`. I'm not sure if I would have gained anything if it had been possible to use `NamespaceScope` but the fact that it only applies in a special case where you have multiple namespaces per file suggests that perhaps it doesn't really belong as a 1st class feature of emitter framework.

#### Circular References Almost Knocks it Out of the Park

When implementing the "namespaces as Python packages" structure, I knew I would need extensive tests for circular references. 