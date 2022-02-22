此扩展提供十二长生运的支持，目前只有五行十二长生。

此扩展以水土同长生，具体结果可见下表。如有火土同长生的需要，调整字典 `zhangShengOfElements` 中 `FiveElement.Earth` 所对应的值即可。

|五行|长生|沐浴|冠带|临官|帝旺|衰|病|死|墓|绝|胎|养|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|木|亥|子|丑|寅|卯|辰|巳|午|未|申|酉|戌|
|火|寅|卯|辰|巳|午|未|申|酉|戌|亥|子|丑|
|金|巳|午|未|申|酉|戌|亥|子|丑|寅|卯|辰|
|水|申|酉|戌|亥|子|丑|寅|卯|辰|巳|午|未|
|土|申|酉|戌|亥|子|丑|寅|卯|辰|巳|午|未|

This extension provides the twelve growth phases (of five elements only currently).

Water and Earth will share the same phases in this extension, and the specific results are shown in the table below. If you want the Fire and Earth sharing the same ones, just modify the value of `FiveElement.Earth` in dictionary `zhangShengOfElements`.

|FiveElement|ZhangSheng|MuYu|GuanDai|LinGuan|DiWang|Shuai|Bing|Si|Mu|Jue|Tai|Yang|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Wood|Hai|Zi|Chou|Yin|Mao|Chen|Si|Wu|Wei|Shen|You|Xu|
|Fire|Yin|Mao|Chen|Si|Wu|Wei|Shen|You|Xu|Hai|Zi|Chou|
|Metal|Si|Wu|Wei|Shen|You|Xu|Hai|Zi|Chou|Yin|Mao|Chen|
|Water|Shen|You|Xu|Hai|Zi|Chou|Yin|Mao|Chen|Si|Wu|Wei|
|Earth|Shen|You|Xu|Hai|Zi|Chou|Yin|Mao|Chen|Si|Wu|Wei|

---

**Codes**
```csharp
using YiJingFramework.FiveElements;
using YiJingFramework.StemsAndBranches;

namespace ExtensionsOfStemsAndBranches
{
    public static class TwelveGrowthPhasesExtensions
    {
        public enum TwelveGrowthPhase
        {
            ZhangSheng = 0,
            MuYu = 1,
            GuanDai = 2,
            LinGuan = 3,
            DiWang = 4,
            Shuai = 5,
            Bing = 6,
            Si = 7,
            Mu = 8,
            Jue = 9,
            Tai = 10,
            Yang = 11
        }

        /// <summary>
        /// <see cref="TwelveGrowthPhase.ZhangSheng"/> of the elements
        /// </summary>
        private static readonly IReadOnlyDictionary<FiveElement, EarthlyBranch> zhangShengOfElements =
            new Dictionary<FiveElement, EarthlyBranch>()
            {
                { FiveElement.Wood, new EarthlyBranch(12) },
                { FiveElement.Fire, new EarthlyBranch(3) },
                { FiveElement.Metal, new EarthlyBranch(6) },
                { FiveElement.Water, new EarthlyBranch(9) },
                { FiveElement.Earth, new EarthlyBranch(9) }
            };

        public static TwelveGrowthPhase GetTwelveGrowthPhase(
            this FiveElement fiveElement, EarthlyBranch branch)
        {
            var difference = branch.Index - zhangShengOfElements[fiveElement].Index;
            return (TwelveGrowthPhase)((difference + 12) % 12);
        }

        public static EarthlyBranch GetBranchByTwelveGrowthPhase(
            this FiveElement me, TwelveGrowthPhase relationship)
        {
            return zhangShengOfElements[me].Next((int)relationship);
        }
    }
}
```

**Usage**
```csharp
[TestMethod()]
public void Usage()
{
    {
        var branchUpper = new EarthlyBranch(2);
        var branchLower = new EarthlyBranch(5);
        var phase = branchUpper.GetFiveElement().GetTwelveGrowthPhase(branchLower);
        // Here GetFiveElement() is defined in Attributes extension.
        var str = $"{branchUpper} comes to {branchLower} which is its {phase}";
        Assert.AreEqual("Chou comes to Chen which is its Mu", str);
    }
    {
        var element = FiveElement.Fire;
        var branch1 = element.GetBranchByTwelveGrowthPhase(
            TwelveGrowthPhasesExtensions.TwelveGrowthPhase.LinGuan);
        var branch2 = element.GetBranchByTwelveGrowthPhase(
            TwelveGrowthPhasesExtensions.TwelveGrowthPhase.DiWang);
        Assert.AreEqual(branch1.GetFiveElement(), element);
        Assert.AreEqual(branch2.GetFiveElement(), element);
        // Except Earth, LinGuan and DiWang of a element will be
        // the two branches with the attribute of this element.
    }
}
```