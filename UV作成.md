# UV作成

## 通常
```glsl
vec2 uv = (2. * gl_FragCoord.xy - resolution) / min(resolution.x, resolution.y);
```

## 短縮<br>
min()しなくてもyのほうがxより小さいことが多いから決め打ちする
```glsl
vec2 uv = (2. * gl_FragCoord.xy - resolution) / resolution.y;
```

ShaderToy<br>
```glsl
vec2 uv = (2.0 * fragCoord - iResolution.xy) / iResolution.y;
```