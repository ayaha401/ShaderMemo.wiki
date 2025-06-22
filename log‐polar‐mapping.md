# log-polar-mapping

![image](https://github.com/user-attachments/assets/a1846535-2eba-44e0-9311-e89470ba4d77)

外に向かってだんだん大きくなる図形を円形に配置できる方法

## ShaderToy
https://www.shadertoy.com/view/tfySzy

## ソースコード
``` GLSL
vec2 logPolar(vec2 pos, float scale, out float mul) 
{
    scale /= PI;
    float r = length(pos);
    pos = vec2(log(r), atan(pos.y, pos.x));

    pos *= scale;
    mul = r / scale;
   
    pos = fract(pos) - 0.5;

    return pos;
}
```