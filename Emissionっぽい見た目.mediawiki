引用先:[リンク](https://docs.google.com/presentation/d/1NGzXCUwpkruvGdBHWNnmT-mgAfT_71uoCnmMRXrZDKk/edit#slide=id.gadb502552c_1_152)
![image](https://github.com/user-attachments/assets/0342a5e5-7b9d-4e64-9a28-ab30b7298a76)<br>
```GLSL
mainEmissive += exp(abs(dist) * - 0.2);
```
をすることでEmissionっぽいことができる

![image](https://github.com/user-attachments/assets/5e8a9b2b-3fa8-40f6-b71c-e76f7756fc06)<br>
1が上限、dが大きくなるほど0に近づく

```GLSL
for(;i<64.;i++)
{
    vec3 rp=cPos+ray*hit;
    dist=map(rp);
    hit+=dist;
    mainEmissive+=exp(abs(dist)*-.2);
    if(dist<eps)
    {
        break;
    }
    col = 0.03*mainEmissive*vec3(1.0, 0.5, 0.1);
}
fragColor = vec4(col,1.);
```
レイマーチングのループごとに距離を加算していく
SDFの表面に近いほど大きな値が加算されてEmissionっぽくなる
