法線情報をいい感じに正しく合成する手法？

たぶんReoriented Norml Mapの略<br>
Re-oriented Normal Mappingって言ってるところもある<br>
[ShaderToy](https://www.shadertoy.com/view/4djSRG)<br>
[解説サイト](https://blog.selfshadow.com/publications/blending-in-detail/)<br>
[ShaderGraph](https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Normal-Blend-Node.html)

|文字|意味|
|---|---|
|s|geometric normal|
|t|base normal|
|u|secondary norma|
|r|reoriented normal|

NormalMapの情報をアンパックしてからテクスチャに格納してる状態に戻す場合<br>
[理解したツイート](https://twitter.com/ayaha__401/status/1608290359431380992?s=20&t=sA2Y4g9QFS9NYpXoYRqRIQ)
```HLSL
// https://blog.selfshadow.com/publications/blending-in-detail/
float3 t = tex2D(texBase,   uv).xyz*float3( 2,  2, 2) + float3(-1, -1,  0);
float3 u = tex2D(texDetail, uv).xyz*float3(-2, -2, 2) + float3( 1,  1, -1);
float3 r = t*dot(t, u)/t.z - u;
return r*0.5 + 0.5;
```

上の手間を省いて使う場合
```HLSL
// https://docs.unity3d.com/Packages/com.unity.shadergraph@6.9/manual/Normal-Blend-Node.html
float3 Blend_RNM(float3 n1, float3 n2)
{
    float3 t = n1 + float3(0, 0, 1);
    float3 u = n2 * float3(-1, -1, 1);
    float3 r = t*dot(t,u)/t.z-u;

    // normalizeするならこうなる
    float3 r = normalize(t*dot(t, u) - u*t.z);
    return r;
}
```


