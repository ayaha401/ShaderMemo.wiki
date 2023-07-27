
![image](https://github.com/ayaha401/ShaderMemo/assets/75297336/ef8e91c6-ef29-40f5-9873-4d8b98620588)


https://www.shadertoy.com/view/DtlyRN

```GLSL
float exp2Fog(float d, float density)
{
    float dd = d * density;
    return exp(-dd * dd);
}

vec3 fogCol = vec3(1., 1., 1.);
float fp = .15;  // fogPower
float fog = exp2Fog(hit, fp);
col = mix(fogCol, col, fog);
```