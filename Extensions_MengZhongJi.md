此扩展提供判断地支孟仲季的支持。

---

**Codes**
```csharp
using YiJingFramework.StemsAndBranches;

namespace ExtensionsOfStemsAndBranches
{
    public static class MengZhongJiExtension
    {
        public enum MengZhongJi
        {
            Meng = 0,
            Zhong = 1,
            Ji = 2
        }

        public static MengZhongJi JudgeMengZhongJi(this EarthlyBranch branch)
        {
            return (MengZhongJi)((branch.Index % 12) % 3);
        }
    }
}
```

**Usage**
```csharp
[TestMethod()]
public void Usage()
{
    var linq = from i in Enumerable.Range(1, 11).Prepend(12)
                let branch = new EarthlyBranch(i)
                select branch.JudgeMengZhongJi();
    var str = string.Join('-', linq);

    Assert.AreEqual("Meng-Zhong-Ji-Meng-Zhong-Ji-Meng-Zhong-Ji-Meng-Zhong-Ji", str);
}
```