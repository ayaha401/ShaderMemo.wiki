## PPSで使えるShaderを書く

シェーダーを`Resources`フォルダーに入れる必要性がある
```hlsl
Shader "Custom/PPS_Dither"
{
    // Propertyはいらない

    SubShader
    {
        Cull Off
        ZWrite Off
        ZTest Always

        Pass
        {
            // HLSLで書く必要性がある
            HLSLPROGRAM
            #pragma vertex VertDefault
            #pragma fragment Frag
            
            // PPSで使うために必要なのでincludeする
            #include "Packages/com.unity.postprocessing/PostProcessing/Shaders/StdLib.hlsl"

            TEXTURE2D_SAMPLER2D(_MainTex, sampler_MainTex);
            TEXTURE2D_SAMPLER2D(_BayerArrayTex, sampler_BayerArrayTex);

            float _MonochromeToggle;

            float4 Frag(VaryingsDefault i) : SV_Target
            {
                float4 texCol = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.texcoord);
                float V = max(texCol.r, max(texCol.g, texCol.b));

                float2 bayerArrayUV = i.texcoord * _ScreenParams.xy/4.;
                float threshold =  SAMPLE_TEXTURE2D(_BayerArrayTex, sampler_BayerArrayTex, bayerArrayUV).r;
                float3 binary = ceil(V - threshold);

                float3 col = saturate(texCol.rgb + _MonochromeToggle) * binary;
                float4 lastCol = float4(col,1.);
                
                return lastCol;
            }
            ENDHLSL
        }
    }
}
```

## PostProcessEffectSettingsを継承したC#を作る

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering.PostProcessing;
using System;

[Serializable]
[PostProcess(typeof(DitheringRenderer), PostProcessEvent.AfterStack, "Custom/PPS_Dither", true)]
public sealed class Dithering : PostProcessEffectSettings
{
    // PostProcessVolumeコンポーネントでの設定項目を作る
    // テクスチャを当てはめる項目
    public TextureParameter bayerArrayTex = new TextureParameter { value = null };

    // Boolを設定項目を作れる
    public BoolParameter monochromeColor = new BoolParameter { value = false };
}
```

## PostProcessEffectRendererを継承したC#を作る
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering.PostProcessing;

public sealed class DitheringRenderer : PostProcessEffectRenderer<Dithering>
{
    // 初期化の時の処理
    public override void Init()
    {
        base.Init();
    }

    public override void Render(PostProcessRenderContext context)
    {
        var sheet = context.propertySheets.Get(Shader.Find("Custom/PPS_Dither"));

        // プロパティをセットする
        if (settings.bayerArrayTex.value != null) sheet.properties.SetTexture("_BayerArrayTex", settings.bayerArrayTex);

        if (settings.monochromeColor != null)
        {
            // ShaderでBoolが使えないからfloatに変換してプロパティをセット
            float monochromeToggle = settings.monochromeColor == false ? 0 : 1;
            sheet.properties.SetFloat("_MonochromeToggle", monochromeToggle);
        }

        context.command.BlitFullscreenTriangle(context.source, context.destination, sheet, 0);
    }

    public override void Release()
    {
        base.Release();
    }
}
```