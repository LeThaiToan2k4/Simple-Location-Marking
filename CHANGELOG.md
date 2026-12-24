# Changelog

## [1.0.0] - Fabric 26.4

### Added

- **Minecraft 26.4 Support:** Added full client-side compatibility for unobfuscated Minecraft Fabric `26.4` producing `simplelocationmarking-fabric-26.4-1.0.0.jar`.

### Changed

- **Target Minecraft & Toolchain:** Upgraded from Minecraft Fabric `26.3` to Minecraft Fabric `26.4` (Java `25`, Gradle `9.9.4`, no-remap Fabric Loom `1.20.2`, Fabric Loader `>= 0.20.1`, Fabric API `0.169.4+26.4`).
- **26.4 Screen & HUD Extraction API Migration:** Updated `LocationListScreen`, `AddWaypointScreen`, and `EditWaypointScreen` to override `Screen#extractBackground(GuiGraphicsExtractor)` and `Screen#extractRenderState(GuiGraphicsExtractor)` using `graphics.mouseX()` and `graphics.mouseY()`, and updated `WaypointHudRenderer` to implement `HudElement#extractRenderState(GuiGraphicsExtractor)` using `graphics.deltaTracker()`.
- **26.4 Sound & Math Helper Migration:** Migrated UI click sound calls to the `26.4` `SimpleSoundInstance.forUI(Holder)` and `SimpleSoundInstance.forUI(Holder, float, float)` overloads, and replaced removed `Mth.clamp` calls with `java.lang.Math.clamp`.
- **Build & Mixin Hygiene:** Hoisted JAR archive name values in `build.gradle` for zero Gradle 9 warnings, verified `GameRendererMixin` descriptor compatibility against `26.4` `GameRenderer#renderLevel()V` and `ProjectionMatrixBuffer#getBuffer(Matrix4f)`, and updated CI workflows and bilingual documentation for `26.4`.

### Fixed

- **Portable Gradle Configuration:** Removed machine-specific `org.gradle.java.home` path from tracked `gradle.properties` so builds remain portable across local environments and CI runners.

### Removed

- **Unused Warning Suppressions & Obsolete Imports:** Removed unnecessary `@SuppressWarnings("unused")` annotations and obsolete `DeltaTracker` / `Mth` imports where superseded by `GuiGraphicsExtractor#deltaTracker()` and `Math.clamp`.
