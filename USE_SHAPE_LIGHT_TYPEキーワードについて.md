`Sprite-Lit-Default`のソースコードなどにある。

## **あくまでも予想**

`Light2D`コンポーネントの`Blending`の`Blend Style`によって使われるキーワードが変化する<br>

<img src="https://user-images.githubusercontent.com/75297336/173172694-b94abf63-d1e4-4558-ac17-105e825c2fef.png" width="640px"><br>
|Blend Style|キーワード|
|---|---|
|Multiply|USE_SHAPE_LIGHT_TYPE_0|
|Additive|USE_SHAPE_LIGHT_TYPE_1|
|Multiply with Mask(R)|USE_SHAPE_LIGHT_TYPE_2|
|Additive with Mask(R)|USE_SHAPE_LIGHT_TYPE_3|

画面内に対応するライトが含まれたらキーワードが使用される

# USE_SHAPE_LIGHT_TYPE_0
`LightingUtility.hlsl`の`#define SHAPE_LIGHT`でプロパティが追加される
|追加されるプロパティ|値|
|---|---|
|_ShapeLightBlendFactors0|1,0,0,0|
|_ShapeLightMaskFilter0|0,0,0,0|
|_ShapeLightInvertedFilter0|0,0,0,0|

# USE_SHAPE_LIGHT_TYPE_1
`LightingUtility.hlsl`の`#define SHAPE_LIGHT`でプロパティが追加される
|追加されるプロパティ|値|
|---|---|
|_ShapeLightBlendFactors1|0,1,0,0|
|_ShapeLightMaskFilter1|0,0,0,0|
|_ShapeLightInvertedFilter1|0,0,0,0|

# USE_SHAPE_LIGHT_TYPE_2
`LightingUtility.hlsl`の`#define SHAPE_LIGHT`でプロパティが追加される
|追加されるプロパティ|値|
|---|---|
|_ShapeLightBlendFactors2|1,0,0,0|
|_ShapeLightMaskFilter2|1,0,0,0|
|_ShapeLightInvertedFilter2|0,0,0,0|

# USE_SHAPE_LIGHT_TYPE_3
`LightingUtility.hlsl`の`#define SHAPE_LIGHT`でプロパティが追加される
|追加されるプロパティ|値|
|---|---|
|_ShapeLightBlendFactors3|0,1,0,0|
|_ShapeLightMaskFilter3|1,0,0,0|
|_ShapeLightInvertedFilter3|0,0,0,0|

