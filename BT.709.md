BT.709について : [wiki](https://ja.wikipedia.org/wiki/Rec._709)

輝度係数([wiki](https://ja.wikipedia.org/wiki/Rec._709#:~:text=%E3%82%82%E6%84%8F%E5%91%B3%E3%81%99%E3%82%8B%E3%80%82-,%E8%BC%9D%E5%BA%A6%E4%BF%82%E6%95%B0,-%5B%E7%B7%A8%E9%9B%86%5D))を利用してモノクロ化できる
```hlsl
float Monochrome(float3 col) 
{
    return(.2126*col.r)+(.7152*col.g)+(.0722*col.b);
}
```