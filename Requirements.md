> [!NOTE]  
> This page is accurate as of `BlackWidow v1.1.8`.

This page describes the compatibility requirements to run BlackWidow.

## Compatibility Table

> [!WARNING]
> 'Supported' means we offer to assist fixing issues caused by BlackWidow on listed MC server versions. Other versions may have reduced or no support.
>
> 'Compatible' means the plugin should run fine on these versions, even if not necessarily 'Supported' by the team.

| Server Software | Supported Versions | Compatible Versions | Minimum Java Version | Notes |
| --- | --- | --- | --- | --- |
| PaperMC | MC 1.21.7 | MC 1.21.x | Java 21 | |
| SpigotMC | MC 1.21.7 | MC 1.21.x | Java 21 | No Paper API!¹ |

> [!IMPORTANT]
> Keep your software up-to-date. For instance, if you're experiencing issues on an old Paper build, we'll ask you to try with the latest.
>
> Although running BlackWidow with server software of a ***compatible*** version *should* work (see table below), if it's not also listed as a ***supported*** version, we likely won't be able to assist if something breaks (and in that case, we encourage you to investigate).

**Notes:**

1. PaperMC provides features used by BlackWidow such as asynchronous command suggestion filtration, which aren't possible on SpigotMC. BlackWidow will automatically choose what features to enable depending on your server software.

## Related Frequently Asked Questions

* **"Will you support older Minecraft or Java versions?"**

  Highly unlikely, read elaboration [here](https://github.com/ArcanePlugins/BlackWidow/wiki/Frequently-Asked-Questions#will-you-support-older-minecraft-or-java-versions).

* **"Will you support BungeeCord, Velocity, Sponge, etc?"**

  Likely, read elaboration [here](https://github.com/ArcanePlugins/BlackWidow/wiki/Frequently-Asked-Questions#will-you-support-bungeecord-velocity-sponge-etc).