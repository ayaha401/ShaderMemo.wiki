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

```HLSL
float3 Blend_RNM(float3 n1, float3 n2)
{
    float3 t = n1 * float3(-1, -1, 1) + float3(0, 0, 1);
    float3 u = n2 * float3(-1, -1, 1);
    float3 r = normalize(t*dot(t, u) - u*t.z);
    return r;
}
```
