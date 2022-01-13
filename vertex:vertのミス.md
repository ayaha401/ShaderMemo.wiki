```ShaderLab
// :の両方にスペースをつけてはいけない
#pragma surface surf Standard fullforwardshadows vertex : vert

// これが正しい
#pragma surface surf Standard fullforwardshadows vertex:vert
```