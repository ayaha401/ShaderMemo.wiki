length()を作る(これが実際のソースコードなのかは不明)
```HLSL
float length(float2 p)
{
  return sqrt(dot(p,p));
}
```