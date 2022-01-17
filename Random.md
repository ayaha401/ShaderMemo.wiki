1次元ノイズ : [The Book of Shaders](https://thebookofshaders.com/10/?lan=jp)
```hlsl
float rand(float n)
{
    return frac(sin(n*10000.0));
}
```

2次元ノイズ : [The Book of Shaders](https://thebookofshaders.com/10/?lan=jp)
```hlsl
float rand (vec2 st) 
{
    return frac(sin(dot(st.xy, vec2(12.9898, 78.233))) * 43758.5453123);
}
```

3次元ノイズ : [参考](http://wordpress.notargs.com/blog/blog/2016/07/12/)
```hlsl
    float rand3(float3 co)
    {
        return frac(sin(dot(co.xyz, float3(12.9898, 78.233, 56.787))) * 43758.5453);
    }
```