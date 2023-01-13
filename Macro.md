# Texture
```hlsl
#define COMIC_SAMPLE_2D_ST(tex, samp, uv)      tex.Sample(samp, uv*tex##_ST.xy+tex##_ST.zw)


// 使うとき
float4 TexColor = COMIC_SAMPLE_2D_ST(_Texture, sampler_MainTex, i.uv.xy);
```

# プリプロセッサ
#ifdef でor<br>
できないらしいので#if definedを使う
```hlsl
#if defined(AAAA) || defined(BBBB)
```

# Deg2Rad
```HLSL
#define DEG2RAD 0.01745329251
```
PI/180 ≈ 0.01745329251...