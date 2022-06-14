# セットアップ(Shader)
```Shaderlab
Shader "TestShader"
{
    Properties{}
    SubShader
    {
        Pass{}
    }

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
        CustomUI.Header("Information");
    }
}

static class CustomUI
{
    private static Rect ShurikenUI(string title)
    {
        var style = new GUIStyle("ShurikenModuleTitle");
        style.margin = new RectOffset(0, 0, 8, 0);
        style.font = new GUIStyle(EditorStyles.boldLabel).font;
        style.border = new RectOffset(15, 7, 4, 4);
        style.fixedHeight = 22;
        style.contentOffset = new Vector2(20f, -2f);
        var rect = GUILayoutUtility.GetRect(16f, 22f, style);
        GUI.Box(rect, title, style);

        return rect;
    }

    public static void Header(string title)
    {
        ShurikenUI(title);
    }

    public static void TextureScaleOffset(MaterialEditor editor, MaterialProperty prop)
    {
        EditorGUI.indentLevel ++;
        editor.TextureScaleOffsetProperty(prop);
        EditorGUI.indentLevel --;
    }
}
```

```C#
// 横に一本線を入れる
private void GUIPartition()
{
    GUI.color = Color.gray;
    GUILayout.Box("", GUILayout.Height(2), GUILayout.ExpandWidth(true));
    GUI.color = Color.white;
}
```

```C#
// バージョンとURLを表示
private void Information()
{
    using (new EditorGUILayout.VerticalScope())
    {
        using (new EditorGUILayout.HorizontalScope())
        {
            EditorGUILayout.LabelField("Version");
            EditorGUILayout.LabelField("Version " + version);
        }

        using (new EditorGUILayout.HorizontalScope())
        {
            EditorGUILayout.LabelField("How to use (Japanese)");
            if (GUILayout.Button("How to use (Japanese)"))
            {
                System.Diagnostics.Process.Start("ここにURL");
            }
        }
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