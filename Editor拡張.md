# セットアップ(Shader)
```Shaderlab
Shader "TestShader"
{
    CustomEditor "TestShaderGUI"
}
```

# セットアップ(C#)
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;

public class TestShaderGUI : ShaderGUI
{
    // MaterialPropertyを書く
    MaterialProperty MainTex;
    MaterialProperty Color;

    public override void OnGUI(MaterialEditor materialEditor, MaterialProperty[] Prop) 
    {
        var material = (Material)materialEditor.target;

        // 初期状態のGUIを表示させる
        // base.OnGUI (materialEditor, Prop);

        MainTex = FindProperty("_MainTex", Prop, false);
        Color = FindProperty("_Color", Prop, false);
    }
}
```

# エラー
<img src = "https://user-images.githubusercontent.com/75297336/150925151-965993d6-5256-422d-b48f-88f69ffea358.png" width="640px"><br>
base.OnGUIで元のGUIを出した状態でさらに拡張しようとするとレイアウトがバグる(たぶん)
```C#
public override void OnGUI(MaterialEditor materialEditor, MaterialProperty[] Prop)
{
    // 元のGUIを表示
    base.OnGUI (materialEditor, Prop);

    // base.OnGUIしてるのにさらにテクスチャのoffsetを出そうとするとレイアウトが崩れる
    materialEditor.TextureScaleOffsetProperty(MainTex);
}
```

<img src="https://user-images.githubusercontent.com/75297336/151112653-d84bc99a-2d13-4766-ab1d-6bd92807b8b6.png" width="640px"><br>
Shader側でattributeを設定してさらにC#で拡張しようとするとレイアウトが重複する
```Shaderlab
// Shader
[Space]
[Header(Toon)]
[IntRange]_Cuts ("Toon Cuts", Range(1, 10)) = 3
```

```C#
// C#
CustomUI.Header("Toon");    // CustomUIは自作クラス
using(new EditorGUILayout.VerticalScope("box"))
{
    materialEditor.ShaderProperty(Cuts, "Toon Cuts");
}
```