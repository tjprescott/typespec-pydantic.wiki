There are some of the issues that the orchestrating emitter has with the current emitter framework.

### Declarations

The API for declarations in the current emitter framework is:
```tsp
this.result.declaration(name, code);
```

There were several issues that had to be worked around because of this. Ultimately, a `DeclarationManager` class was created to try and group these workarounds together.

1. Difficult to omit declarations or declare something by name only
2. Difficult to know if a particular thing has already been declared
3. Unable to declare things that need to be emitted later

#### 1. Omitting Declarations

I need to declare something so that the rest of the internal type resolution logic knows it exists but otherwise do not want to emit it. The declaration API requires you to provide code. Providing empty string seems to suffice in simple cases--no code get emitted. However, then later logic would say "if nothing should be emitted, then don't bother emitting this file" which relied on the count of declarations (`sourceFile.globalScope.declarations.length`). This was intended to count the number of declarations that would be _emitted_ but it also counts these "invisible" declarations. I had to start setting a `meta["omit"]` property on the declaration to filter these out.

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

Overall, what I need to do is create a class called MyString and return its name here. But this is my only chance to output something, and given that I'm in the middle of emitting Foo, what I have to return here is `MyString`. But now I need some way to know that I need to emit the actual class definition for `MyString` and there's no way to do that with the emitter framework. If I try to do it here, it would produce gibberish. Instead, I take the `Model` object (or `Scalar` since they can also be templated) and I add it to the DeclarationManager as a "deferred declaration" and then later on (when creating the source file) I iterate through the deferred declarations and ensure a class block is output for them. They exist entirely outside of the emitter framework's declarations model.

