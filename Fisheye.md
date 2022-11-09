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

```GLSL
void main(void)
{
    vec2 uv=(2.*gl_FragCoord.xy-resolution)/resolution.y;
    float zfacter=(1.-.5*length(uv))*1.3;
    float dist,hit,i=0;
    vec3 cPos=vec3(0,sin(time)*2.3,-time);
    vec3 cDir=normalize(vec3(0,0,-1));
    vec3 cUp=vec3(0,1,0);
    vec3 cSide=cross(cDir,cUp);
    vec3 ray=normalize(cSide*uv.x+cUp*uv.y+cDir*zfacter);
    // あとはレイマーチングのやり方
}
```