Expr
=====

`akarin.Expr` is an enhanced version of [`std.Expr`](http://www.vapoursynth.com/doc/functions/expr.html).

## Enhancements
- New math operators
  - `sin`, `cos`: due to be added to `std.Expr` version R54 ([PR #693](https://github.com/vapoursynth/vapoursynth/pull/693))
  - `%`: fmod operator
  - `trunc`, `round`, `floor`
- New constant operators
  - `N` to access the current 0-based frame number
  - `X` and `Y` to access the current pixel's absolute coordinate (note: in chroma planes, the number includes subsampling, i.e. for YUV420, `X` in chroma planes only ranges from 0 to width/2-1.
  - `width` and `height`: access the plane width and height.
  - Frame property access: use `x.PropertyName` to access clip x's frame property `PropertyName`.
- Temporary variables: these variable does not preserve across pixels though, as limited by the SIMD nature of the implementation.
  - `var@` to load a local variable onto stack.
  - `var!` to store the top of the stack to variable `var` and pop it from the stack.
- Relative Pixel Access: `x[relX,relY]`.
  - -width < relX < width and -height < relY < height
  - out of bound pixel accesses are clamped to the edge. i.e., `x[relX,relY]` access the pixel at location `[clamp(X+relX,0,width-1),clamp(Y+relY,0,height-1)]`.


## Implementations
There are two implementations in the repository, which is selected at the build time.
- legacy version: using the same JIT framework as `std.Expr`
  - Feature limits to: `sin`,`cos`, `N`, `X`, `Y`, `pi`, `trunc`, `round`, frame property access features.
  - No longer actively developed. As the LLVM version is better in every aspect.
- LLVM version (lexpr): using LLVM framework.
  - Actively developed
  - Works on more than x86 platforms
  - Supports all enhancements
  - Can handle much larger/complicated expressions than the legacy version.


## Rationales and Examples

### Temporary variable access