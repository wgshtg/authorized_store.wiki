## C# Coding Style
在程式碼撰寫上時常會有各自的偏好與風格，故下述列出幾點較為常見、容易有不同風格的撰寫方式，並定義統一撰寫風格。

### 每個 If-Else 和 Else If 都要使用 `{}` 包住陳述句，並在 `{}` 結束後加入空白列，再接著撰寫。
```csharp
if (1 == 1)
{
    ...
}

if (1 != 1)
{
    ...
}
```

### 函式陳述句內的 `return` 前應為空白列，若只有 `return` 則不需要。
```csharp
public void A()
{
    var a = 123;

    return a;
}

public void B(int number)
{
    return number;
}
```
參考連結
- https://docs.microsoft.com/zh-tw/dotnet/csharp/fundamentals/coding-style/coding-conventions(主要參考)
- https://google.github.io/styleguide/csharp-style.html