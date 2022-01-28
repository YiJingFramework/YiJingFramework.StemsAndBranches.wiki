此拓展提供干支的阴阳五行属性的支持。

This extension provides yin-yang attributes and five element attributes of stems and branches.

下表为此拓展所提供的结果。在使用前请确认是否符合你的流派。

Here's a table for this extension's result. Make sure it matches your expectation before using:

|干支|阴阳|五行|
|:-:|:-:|:-:|
|甲|阳|木|
|乙|阴|木|
|丙|阳|火|
|丁|阴|火|
|戊|阳|土|
|己|阴|土|
|庚|阳|金|
|辛|阴|金|
|壬|阳|水|
|癸|阴|水|
|-|-|-|
|子|阳|水|
|丑|阴|土|
|寅|阳|木|
|卯|阴|木|
|辰|阳|土|
|巳|阴|火|
|午|阳|火|
|未|阴|土|
|申|阳|金|
|酉|阴|金|
|戌|阳|土|
|亥|阴|水|

|stem or branch|yin-yang|five element|
|:-:|:-:|:-:|
|Jia|Yang|Wood|
|Yi|Yin|Wood|
|Bing|Yang|Fire|
|Ding|Yin|Fire|
|Wu|Yang|Earth|
|Ji|Yin|Earth|
|Geng|Yang|Metal|
|Xin|Yin|Metal|
|Ren|Yang|Water|
|Gui|Yin|Water|
|-|-|-|
|Zi|Yang|Water|
|Chou|Yin|Earth|
|Yin|Yang|Wood|
|Mao|Yin|Wood|
|Chen|Yang|Earth|
|Si|Yin|Fire|
|Wu|Yang|Fire|
|Wei|Yin|Earth|
|Shen|Yang|Metal|
|You|Yin|Metal|
|Xu|Yang|Earth|
|Hai|Yin|Water|

---

**代码 Codes**

```csharp
using YiJingFramework.Core;
using YiJingFramework.FiveElements;
using YiJingFramework.StemsAndBranches;

namespace ExtensionsOfStemsAndBranches
{
    public static class Attributes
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

**用例 Usage**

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