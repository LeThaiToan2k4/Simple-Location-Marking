# Changelog

## [1.0.0] - Fabric 26.4.1

### Added

- **Minecraft 26.4.1 Support:** Added full client-side compatibility for unobfuscated Minecraft Fabric `26.4.1` producing `simplelocationmarking-fabric-26.4.1-1.0.0.jar`.

### Changed

- **Target Minecraft & Toolchain:** Upgraded from Minecraft Fabric `26.4` to Minecraft Fabric `26.4.1` (Java `25`, Gradle `9.9.4`, no-remap Fabric Loom `1.20.2`, Fabric Loader `>= 0.20.1`, Fabric API `0.170.1+26.4.1`).
- **26.4.1 Runtime, Screen & HUD Verification:** Verified `Screen#extractBackground(GuiGraphicsExtractor)`, `Screen#extractRenderState(GuiGraphicsExtractor)`, `HudElement#extractRenderState(GuiGraphicsExtractor)`, `SimpleSoundInstance.forUI(...)`, and `GameRendererMixin` (`GameRenderer#renderLevel()V` and `ProjectionMatrixBuffer#getBuffer(Matrix4f)`) against Minecraft `26.4.1` with strict Mixin bytecode verification (`-Dmixin.debug.verify=true`).
- **CI & Documentation Sync:** Updated GitHub Actions build/release artifact names and bilingual (`en_us` / `vi_vn`) installation documentation for Minecraft `26.4.1`.

### Fixed

- **Cross-Mod Mixin & Environment Safety:** Confirmed non-destructive `@ModifyArg` projection matrix capture, strict client-only environment isolation (`"environment": "client"`), and portable `gradle.properties` configuration with zero local JDK paths.

### Removed

- **Legacy 26.4 Pinning:** Removed `26.4`-pinned Fabric API dependency and artifact version references in favor of `26.4.1`.
