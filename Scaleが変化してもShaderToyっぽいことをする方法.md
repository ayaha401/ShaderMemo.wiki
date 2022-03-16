[サンプルコード](https://github.com/ayaha401/UseObjectScaleInShader)
```HLSL
// 一部抜粋
struct v2f
{
    float2 uv : TEXCOORD0;
    float4 vertex : SV_POSITION;
    float2 scale : TEXCOORD1;
};

v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    float scaleX = length(float3(unity_ObjectToWorld[0].x, unity_ObjectToWorld[1].x, unity_ObjectToWorld[2].x));
    float scaleZ = length(float3(unity_ObjectToWorld[0].z, unity_ObjectToWorld[1].z, unity_ObjectToWorld[2].z));
    o.scale = float2(scaleX,scaleZ);
    o.uv = v.uv.xy * o.scale;
    return o;
}

float4 frag (v2f i) : SV_Target
{
    i.uv=(i.uv*2.-i.scale)/min(i.scale.x,i.scale.y);
    float d = map(i.uv);
    float3 col=fixed3(d,d,d);
    float4 lastCol = float4(col,1);
    return lastCol;
}
```

頂点シェーダー内でオブジェクトのスケールを計算し、uvをスケール倍（UnityのテクスチャのTilingを有効にするのと同じ計算方法）

```HLSL
i.uv=(i.uv*2.-i.scale)/min(i.scale.x,i.scale.y);
```
は
```GLSL
vec2 uv=(gl_FragCoord.xy*2-resolution)/min(resolution.x, resolution.y);
```
と同じ

テクスチャを張りたかったら別でUV作る必要性多分ある