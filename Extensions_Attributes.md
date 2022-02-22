此扩展提供干支的阴阳五行属性的支持。

下表为此扩展所提供的结果。在使用前请确认是否符合你的流派。

|干支|甲|乙|丙|丁|戊|己|庚|辛|壬|癸|-|子|丑|寅|卯|辰|巳|午|未|申|酉|戌|亥|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|阴阳|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|-|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|阳|阴|
|五行|木|木|火|火|土|土|金|金|水|水|-|水|土|木|木|土|火|火|土|金|金|土|水|

This extension provides yin-yang attributes and five element attributes of stems and branches.

Here's a table for this extension's result. Make sure it matches your expectation before using:

|stems and branches|Jia|Yi|Bing|Ding|Wu|Ji|Geng|Xin|Ren|Gui|-|Zi|Chou|Yin|Mao|Chen|Si|Wu|Wei|Shen|You|Xu|Hai|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|yin-yang|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|-|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|Yang|Yin|
|five element|Wood|Wood|Fire|Fire|Earth|Earth|Metal|Metal|Water|Water|-|Water|Earth|Wood|Wood|Earth|Fire|Fire|Earth|Metal|Metal|Earth|Water|

---

**Codes**

```csharp
using YiJingFramework.Core;
using YiJingFramework.FiveElements;
using YiJingFramework.StemsAndBranches;

namespace ExtensionsOfStemsAndBranches
{
    public static class AttributesExtensions
    {
        public static FiveElement GetFiveElement(this HeavenlyStem stem)
        {
            return (FiveElement)((stem.Index - 1) / 2);
        }

        public static FiveElement GetFiveElement(this EarthlyBranch branch)
        {
            if (branch.Index % 3 == 2)
                return FiveElement.Earth;

            return (branch.Index / 3) switch
            {
                0 or 4 => FiveElement.Water,
                1 => FiveElement.Wood,
                2 => FiveElement.Fire,
                _ => FiveElement.Metal // 3
            };
        }

        public static YinYang GetYinYang(this HeavenlyStem stem)
        {
            return new YinYang(stem.Index % 2 == 1);
        }

        public static YinYang GetYinYang(this EarthlyBranch branch)
        {
            return new YinYang(branch.Index % 2 == 1);
        }
    }
}
```

**Usage**

```csharp
[TestMethod()]
public void Usage()
{
    YinYang yinYangOfYi = new HeavenlyStem(2).GetYinYang();
    FiveElement fiveElementOfChou = new EarthlyBranch(2).GetFiveElement();

    Assert.AreEqual(YinYang.Yin, yinYangOfYi);
    Assert.AreEqual(FiveElement.Earth, fiveElementOfChou);
}
```