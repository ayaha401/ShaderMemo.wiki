1次元ノイズ
```hlsl
float rand(float n)
{
    return frac(sin(n*10000.0));
}
```

2次元ノイズ : 参考:[https://thebookofshaders.com/10/?lan=jp]
```hlsl
float random (vec2 st) 
{
    return fract(sin(dot(st.xy, vec2(12.9898, 78.233))) * 43758.5453123);
}
```