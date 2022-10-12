**What is this mod?**

> This mod aims to allow disabling recipes without having to use shabby scripting methods as do implement KubeJs or CraftTweaker.

**How does it work?**

> Rather than removing the recipes, I prevent them to be loaded from the beginning. As recipes are, by default, loaded as resources (the very same way it would load datapacks' recipes), I only have to plug myself into the vanilla resource loader and cancel reading the targeted recipes.

**Why?**

> Why not?
> 
> Also I missed being able to easily disable recipes as the [LibCD](https://github.com/CottonMC/LibCD) mod, so... here I am.

**What do I do if there is a problem with this mod?**

> While the first thing I would say is to [open an issue](https://github.com/NerjalNosk/RecipeDisabler/issues/new/choose), I'd still like to first divide it all in multiple type of problems.
> * The "I don't get it" problem
>   * That's why you're here, please keep on reading
> * The "My config gets reset" problem
>   * If that happens, then then problem is from you editing the config: something doesn't fit to the JSON format. Search either `RecipeDisabler` or `config` in your logs to find the cause output.
> * The "My recipe doesn't get disabled" problem
>   * I highly recommend you to use a mod such as [REI](https://github.com/shedaniel/RoughlyEnoughItems) or [EMI](https://github.com/emilyploszaj/emi) to check the actual recipe ID. Then follow up to the next options:
>     * If you did a typo... What else do I have to say?
>     * If you used RegEx to check the recipe... Please remember that this is *JAVA*, thus the RegEx used is the default JLang RegEx! There might very well be expression parts you use that are not shared by the currently used RegEx. So please keep in mind that and report to a RegEx tester (such as [Regex Tester](https://www.regextester.com/)). Otherwise... Fall down to the next option.
>   * If the recipe is actually from some specific mod which I haven't specifically made (or updated) a custom compatibility with recently, please do not hesitate to [open an issue](https://github.com/NerjalNosk/RecipeDisabler/issues/new/choose)!
> * The "My game crashes" problem
>   * Please refer to your crashlog ; if there is none, clear your mod folder and redownload **every single mod** (yes, I know, that might be a lot), and make sure to do it *from the right sources* (most often it will be [CurseForge](https://www.curseforge.com/minecraft/mc-mods), [Modrinth](https://modrinth.com/mods), or directly [GitHub](https://github.com)) ; otherwise, please track down the issue: are you sure it comes from my mod? If you are certain, then please proceed to [opening an issue](https://github.com/NerjalNosk/RecipeDisabler/issues/new/choose), and don't forget to give as well your logs and crashlogs, which I'd need to track down the real source of the issue.

**Any other question?**

> Don't hesitate to ask in the [discussions](../discussions) tab! Interesting/repetitive questions might as well get to be answered here.