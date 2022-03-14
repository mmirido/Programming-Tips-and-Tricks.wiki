This is super lazy way (easiest too) to create a `Singleton` in C#

```C#
public sealed class ClassName
{
    #region Singleton
    private static readonly Lazy<ClassName> lazy = new Lazy<ClassName>(() => new ClassName());
    public static ClassName Instance => lazy.Value;
    #endregion

    #region Constructor
    private ClassName() { }
    #endregion
}
```

Credits: An [article](https://csharpindepth.com/articles/singleton) from [C# in Depth](https://csharpindepth.com)