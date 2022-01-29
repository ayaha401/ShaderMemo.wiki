視野を作る

```glsl
const float PI = acos(-1.);
const float DEG2RAD = PI/180;

void main(void)
{
    vec2 uv = (gl_FragCoord.xy * 2. - resolution.xy)/resolution.y;
    float fov = 60.;
    float zfacter = 1./tan(fov*.5*DEG2RAD);
    vec3 ro = vec3(0., 0., 5.);
    vec3 rd = normalize(vec3(uv.xy, -zfacter));
    // あとはレイマーチングの書き方
}
```