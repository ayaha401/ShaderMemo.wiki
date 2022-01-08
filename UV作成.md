# UV作成

通常
```glsl
vec2 uv = (2. * gl_FragCoord.xy - resolution) / min(resolution.x, resolution.y);
```

短縮
```glsl
vec2 uv = (2. * gl_FragCoord.xy - resolution) / resolution.x;
```