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
    vec3 L=normalize(vec3(1));
    vec3 col=vec3(0);
    for(;i<64;i++)
    {
        vec3 rp=cPos+ray*hit;
        dist=map(rp);
        hit+=dist;
        if(dist<eps)
        {
            vec3 N=makeN(rp);
            float diff=dot(N,L);
            col=vec3(1)*diff;
        }
    }
    fragColor = vec4(col,1.);
}
```