```hlsl
float rand(float n)
{
    return frac(sin(n*10000.0));
}
```