魚眼レンズを作る

```glsl
void main(void)
{
    vec2 uv = (gl_FragCoord.xy * 2. - resolution.xy)/resolution.y;
    float zfacter = 1.-.5*length(uv);
    vec3 ro = vec3(0., 0., 5.);
    vec3 rd = normalize(vec3(uv.xy, -zfacter));
    // あとはレイマーチングの書き方
}
```