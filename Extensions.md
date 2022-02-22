我们原计划打算另外制作一个包 [YiJingFramework.StemsAndBranches.Relationships](https://github.com/YiJingFramework/YiJingFramework.StemsAndBranches.Relationships.git) 但发现这会过于复杂，便考虑在这里直接给出扩展。如果你需要使用这些扩展，可以直接把代码复制到你的项目中使用，也可以根据需要随意修改。

扩展用到的包都可以在 [nuget.org](https://www.nuget.org/) 找到，包括：
- (YiJingFramework.StemsAndBranches)
- YiJingFramework.Core
- YiJingFramework.FiveElements

We originally planned to make another package [YiJingFramework.StemsAndBranches.Relationships](https://github.com/YiJingFramework/YiJingFramework.StemsAndBranches.Relationships.git) but we found it too complicated. And we have decided to directly provide some extensions here instead. If you need one, feel free to copy the codes into your project and modify them as you like.

All the packages used by the extensions could be found on [nuget.org](https://www.nuget.org/), including:
- (YiJingFramework.StemsAndBranches)
- YiJingFramework.Core
- YiJingFramework.FiveElements

**扩展 Extensions**

> Some extensions might be related to some complicated concepts that we can't find an accurate express in English. Please refer to the Chinese description in that case.

- [Attributes](./Extensions_Attributes): 阴阳五行属性 yin-yang and five element attributes
- [BranchRelationships](./Extensions_BranchRelationships): 地支刑冲破害合（六合） the relationships called Xing, Chong, Po, Hai and He(LiuHe) between the branches
- [TwelveGrowthPhases](./Extensions_TwelveGrowthPhases): 十二长生（目前只支持五行十二长生） the twelve growth phases (of five elements currently)