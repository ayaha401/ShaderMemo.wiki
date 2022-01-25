セットアップ(Shader)<br>
```Shaderlab
Shader "TestShader"
{
    CustomEditor "TestShaderGUI"
}
```

セットアップ(C#)<br>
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