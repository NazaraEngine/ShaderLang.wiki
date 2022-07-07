# NZSL modules

Each .nzsl file defines a module as its first statement.

Example:
```rs
[nzsl_version("1.0")]
module;
```

This is required as it gives two very important pieces of information to the compiler:

1) The NZSL version this file was written against (currently only 1.0 is available but this is expected to change in the future).
2) The module name, if any.

Here we are declaring an anonymous module, which is common for shaders directly given to the application/compiler, but giving it a name makes it importable in other shader sources, example:

**Debug.nzsl:**
```rs
[nzsl_version("1.0")]
module Debug;

[export]
fn GetDebugColor() -> vec3[f32]
{
    return vec3[f32](0.0, 1.0, 0.0);
}
```

**Forward.nzsl:**
```rs
[nzsl_version("1.0")]
module;

import GetDebugColor from Debug;

struct FragOut
{
    [location(0)] color: vec3[f32]
}

[entry(frag)]
fn main() -> FragOut
{
    let output: FragOut;
    output.color = GetDebugColor();
    return output;
}
```

The keys to this system are the `import` statement and the `[export]` attributes, which work together to make functions, structs, etc. usable in other files.

So, how does it work?

## What's the difference between modules and #include?

Some C-like languages (such as C, C++, HLSL, GLSL with extensions, and more) uses the `#include` directive to import content from other files.

`#include` simply copy the content of a file (generally a header) inside another, recursively, and then the compiler compiles the big concatenation of all those files.  
This means headers are processed (parsed and compiled) multiple times which slows down compilation. You also cannot choose what you want to import (including a file declaring 100 functions to only use one means 99 functions declarations will be parsed for nothing).

NZSL (and many modern languages) uses modules which have the following advantage:

- Every module has its own scope, importing a module doesn't leak its scope into yours.
- Modules needs to be parsed and compiled only once
- You can choose what you want to import from a module

Non-necessary statements are discarded except when required, for example:

**Module:**
```rs
[nzsl_version("1.0")]
module Module;

struct Foo
{
    data: i32
}

[export]
struct Bar
{
    foo: Foo
}

struct Baz
{
}
```

**Shader:**
```rs
[nzsl_version("1.0")]
module;

import Bar from Module;

// Bar identifier can be used

fn GetData(bar: Bar) -> i32
{
    return bar.foo.data; // While we can't use the Foo identifier, we can access it indirectly
}
```

Here `Bar` exists as we asked for it, `Foo` exists as well (as it's required for `Bar`) but its identifier doesn't (which mean there's no `Foo` identifier here). `Baz` simply doesn't exist as we did not ask for it (and it's not required).

## Import

`import` statements can appear anywhere in a source file and can import from 1 to N identifiers exported in another module.  
Modules are exclusively referenced by the name they defined in their `module` directive, their file path don't play any role in the name passed to `import`.

Examples:

```rs
import Identifier from Module;
```
Imports the `Identifier` from the referenced module.

```rs
import Identifier as Id from Module;
```
Imports the `Identifier` from the referenced module under the name `Id`.

```rs
import Identifier, Identifier2 from Module; 
```
Imports both `Identifier` and `Identifier2` from the referenced module

```rs
import * from Module;
```
Imports every exported identifier from the referenced module.

Those can be combined:

```rs
import Identifier, Identifier2 as Id2, * from Module;
```
Imports Identifier, Identifier2 under the name `Id2` and everything else under its original name from the referenced module.

Multiple import from the same module are supported as well:
```rs
import Identifier from Module;

// Identifier can be used here

import Identifier2 from Module;

// Identifier and Identifier2 can be used here
```

It is an error to use multiple wildcards or import the same identifier twice in the same import directive:
```rs
import *, * from Module; // CImportMultipleWildcard error: only one wildcard can be present in an import directive
import * as Y from Module; // CImportWildcardRename error: wildcard cannot be renamed
import X, X from Module; // CImportIdentifierAlreadyPresent error: X identifier was already imported
```

However, importing the same identifier twice in two separate `import` statements is supported:
```rs
import X from Module;
import X from Module; //< does not trigger an error (but does nothing)
```
this can be useful to import one identifier to two separate names:
```rs
import X as FirstId from Module;
import X as SecondId from Module;

// FirstId and SecondId reference the same identifier
```

## Export

In a module, only statements decorated with `[export]` can be imported in another module.  
The following statements can be decorated with the `[export]` attribute:

- Const
- Functions declarations
- Structure declarations

In the future, it may be possible to export something under another name:
```rs
[export("Foo")]
struct Bar {}

// Bar struct is exported as Foo
```
