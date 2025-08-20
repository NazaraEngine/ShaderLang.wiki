# NZSL changelog

This changelog is for the language part, for the library or compiler changelog see [releases](https://github.com/NazaraEngine/ShaderLang/releases).

# NZSL 1.1

## New features:

### Untyped literals

Beginning with NZSL 1.1, integer and floating-point literals are no longer automatically typed as i32 and f32. They are now represented by specialized types (IntLiteral and FloatLiteral), which can be implicitly converted to the appropriate integer or floating-point type.

```rs
const VertexLocation: u32 = 0; //< this doesn't compile in NZSL 1.0 but compiles in NZSL 1.1
const VertexLocation: u32 = u32(0); //< this compile in NZSL 1.0 and NZSL 1.1
const VertexLocation: u32 = 0.0; //< this doesn't compile in both NZSL 1.0 and 1.1 (FloatLiteral cannot be cast to integer types)
```

Literals are resolved based on immediate context (const/variable declarations, function parameters, intrinsic constraints, for range types), if no context is available they are resolved to `f32` and `i32` by default.

```rs
const Foo = 0; //< i32
const Bar: u32 = 1; //< u32
const Baz: u32 = -1; //< error: u32 cannot represent -1

fn Qux()
{
    let x = min(1, u32(2)); //< 1 is resolved to u32 because min intrinsic requires that its parameter share the same type
    let lightCount: u32 = 4;
    for x in 0 -> lightCount //< NZSL 1.0 required an explicit cast from 0 to u32, NZSL 1.1 resolves 0 to u32 automatically
    {
    }
}
```

This change may break existing code, in NZSL 1.0 for convenience attributes taking a `u32` value (such as `[set(x)]`, `[binding(x)]` and `[location(x)]`) would silently accept a `i32` value, this is no longer the case.

```rs
option Loc: i32 = -1;

struct Foo
{
    [location(0)] //< valid in both NZSL 1.0 and NZSL 1.1
    x: i32,

    [location(Loc)] //< valid in NZSL 1.0 (if Loc is set to a positive value), forbidden in NZSL 1.1
    y: i32
}
```

### Vector deduced type

It's now possible to declare a vector of any size without specifying its type, letting the compiler resolve it from the context.

```rs
let x = vec3(1.0, 2.0, 3.0); //< x is a vec3[f32]
let x = vec4(1, 2, u32(3), 4); //< x is a vec4[u32]
let x: vec2[f64] = vec2(1.0, 2.0); //< x is a vec2[f64]
```

It follows the same rules as literal types, 

### Support for [scalar](https://github.com/KhronosGroup/GLSL/blob/main/extensions/ext/GL_EXT_scalar_block_layout.txt) layout

*Implemented by @exdal*

This layout aligns values only to the scalar components of the block and its composite members.

```rs
[layout(scalar)]
struct Foo
{
	v0: vec3[f32], //< offset 0
	v1: vec3[f32]  //< offset 12
}
```

### Support for nested block comments

NZSL 1.0 lexer didn't understand block comment (`/* */`) inside another block comment and would end the comment at the first `*/`.

This has been improved in NZSL 1.1

```rs
/* We begin a block comment

  /* And another one

  */ //< end of block comment in NZSL 1.0

*/ //< end of block comment in NZSL 1.1
```

# NZSL 1.0

Initial release.