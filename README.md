# Metallum iOS Build (no-upcall patch)

An unofficial build setup for [Metallum](https://github.com/kokodio/metallum) **version 0.0.25** (upstream commit `467d312`), an experimental Metal rendering backend for Minecraft, patched so it can run on iOS launchers.

This repository does **not** contain Metallum's source code. It contains:

- `metallum-no-upcall.patch`: a small patch applied to upstream Metallum 0.0.25 (commit `467d312b8bc68ee3210697f01855244e8f2831a2`) at build time.
- `codemagic.yaml`: a [Codemagic](https://codemagic.io) workflow that clones upstream, checks out the pinned 0.0.25 commit, applies the patch and builds the mod jar.

## What the patch changes

Upstream Metallum waits for the GPU using an Objective-C completion block, which needs a Java foreign-function *upcall stub*. On some iOS launchers (tested on iOS 27.3 with a JIT26 launcher) creating an upcall stub crashes the app with `Fatal signal 10`.

The patch removes `ObjCBlock` / `addCompletedHandler` from `MetalCommandEncoder` and instead polls `MTLCommandBuffer.status()` until it is `Completed` or `Error`. The in-flight frame limit (3) and the 5 second timeout are unchanged.

## Requirements

- iPhone/iPad with a launcher that can run Minecraft Java with Java 25 and SDL3 (JIT enabled)
- Minecraft 26.3, Fabric Loader 0.19.5 or newer
- Sodium (Metallum 0.0.25 is built against `mc26.3-0.9.2`; 0.9.4-beta.3 was also seen working)

## Build

1. Put `codemagic.yaml` and `metallum-no-upcall.patch` in the root of a Git repository.
2. Add the repository to Codemagic and select the `metallum-no-upcall` workflow.
3. Download `metallum-0.0.25.jar` from the build artifacts (not the `-sources` or `-dev` jars).

## Install

1. Copy the jar into your launcher's `mods` folder together with Fabric API dependencies and Sodium.
2. Check that the copied file is about 1.3 MB; a smaller file is probably corrupted (`zip END header not found`).
3. In Minecraft, open Video Settings, then set Graphics API to "Prefer Metal".

## Status

Experimental. Tested to reach the main menu and render the world on an iPhone 15 Pro. Longer play sessions are not yet verified. Performance and stability may vary.

## Credits

- [kokodio](https://github.com/kokodio) for Metallum and metal-jvm.
- Sodium and the Fabric project.

## License

MIT. See [LICENSE](LICENSE). Upstream Metallum is also MIT licensed, and its copyright notice is kept.

This project is not affiliated with Mojang, Microsoft or Apple. Minecraft is a trademark of Mojang AB.
