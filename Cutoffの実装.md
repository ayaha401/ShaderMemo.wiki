```hlsl
Properties
{
    // cutoffするための閾値
    _Cutoff ("Cutoff", Range(0.0, 1.0)) = 0.5
}

SubShader
{
    Tags
    {
        "Queue"="AlphaTest"
        "RenderType"="TransparentCutout"
    }
    CGPROGRAM
    // alphatest:_Cutoffをつける
    // _Cutoffは上のPropertiesで宣言した名前
    #pragma surface surf Standard fullforwardshadows alphatest:_Cutoff vertex:vert addshadow
    ENDCG
}
```