There are some of the issues that the orchestrating emitter has with the current emitter framework.

### Declarations

The API for declarations in the current emitter framework is:
```tsp
this.result.declaration(name, code);
```

There were several issues that had to be worked around because of this. Ultimately, a `DeclarationManager` class was created to try and group these workarounds together.

1. You often need to declare something so that the rest of the internal type resolution logic knows it exists but otherwise do not want to emit it. Yet you are required to provide code. Providing empty string seems to suffice in simple cases, but there was other logic where we take some action based on the count of declarations (`sourceFile.globalScope.declarations.length`). This was intended to count the number of declarations that would be _emitted_ but it also counts these "invisible" declarations. I had to start setting a `meta["omit"]` property on the declaration to filter these out.

