Welcome to the Trident Compound Wiki!

Trident Compound is a set of shadable tools to reduce the boilerplate needed when developing mods for [Minecraft](https://minecraft.net) using the [NeoForge](https://neoforged.net) API.

Compound is intended to be shaded into a project at compile time and not to be installed as a separate dependency for each mod that uses it. This makes things easier for the end user, and means that more than one mod can have a dependency on different versions of Compound without worrying about conflicting APIs.

To reduce file sizes when adding Compound to your codebase the project has been split into different modules that are all published as an independent artifact on the [Trident Maven](https://repo.tridevmc.com/com/tridevmc/compound/).

For information about each module included in Compound see the [[Modules|Modules]] page.

If you aren't sure how to shade a library into your existing codebase please see the [[Adding Compound|Adding Compound]] page.
The [composable UI guide](Composable-UI) covers the Compound 2.0 framework under review in [PR #4](https://github.com/TridentMC/Compound/pull/4). For 1.x, use the [legacy UI guide](Legacy-UI).
