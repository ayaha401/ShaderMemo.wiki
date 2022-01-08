# UV作成
```glsl
vec2 uv = (2. * gl_FragCoord.xy - resolution) / min(resolution.x, resolution.y);
```