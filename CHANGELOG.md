# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-23

### Added
- Offline self-contained Three.js HTML export (`offline=True` by default on `PadelVisualizer`, `from_parquet`, `from_csv`, `to_html`, `export_html`, and `serve`) bundling a gzip-compressed Three.js r170 runtime (`three`, `OrbitControls`, `GLTFLoader`, `SkeletonUtils`) in `padelkit.viz.vendor` so exported HTML studios run with zero internet access or `file://` restrictions, while preserving lightweight jsDelivr CDN loading via `offline=False`.
- Full FIP court and ball regulations in `padelkit.court` and `padelkit.physics`: configurable lateral doorways (`SideAccess`, overhead mesh lintel, `DoorState`, `is_doorway_opening_at()`), side-wall profiles (`SideWallProfile.STEPPED` / `UNIFORM`, `EnclosureVariant.V1` / `V2`), Rule 16 `SafetyZone`, physical indoor `ceiling_height`, official and tournament colors (`CourtSurfaceColor`, `BallColor`), high-altitude balls (`BallProperties.high_altitude()`), and compliance validation (`is_fip_compliant()`, `fip_compliance_issues()`).
- Automatic FIP Rule 5 court end changes in `padelkit.scoring` (`side_changes`, `team_a_side`, `is_side_change`).
- CC0 multi-material avatar support, female avatar retargeting, player tint variation, gait loops, studio PMREM IBL lighting, and texture anisotropy in `PadelVisualizer`.
- PEP 561 `src/padelkit/py.typed` marker, Diátaxis separation between conceptual guides and 1:1 API reference pages in `docs/`, new 3D vector SVG schematics (enclosure variants, side-access doorways, and `CameraPreset` frustums), and CI API sync tests (`tests/test_docs_api_sync.py`).

### Fixed
- Made the Magnus lift coefficient `C_L(S)` in `BallPhysicsEngine.compute_acceleration()` continuous as spin approaches zero (`S / (2.32 * S + 0.4)` instead of jumping discontinuously at `omega = 1e-6`).
- Fixed 3D padel racket thickness, Y-Z bridge orientation, and opaque faces in `PadelVisualizer`.

## [0.1.0] - 2026-11-09

### Added
- `padelkit.camera` module (`Camera`, `CameraIntrinsics`, `CameraExtrinsics`, `CameraDistortion`, `CameraPreset`, `DistortionModel`) for 3D-to-2D projection, lens distortion (Brown-Conrady & Fisheye), 2D-to-3D ray/plane intersection, and automatic 6-DoF camera calibration from 2D court landmarks (`Camera.from_landmarks()`, `floor_homography`).
- `padelkit.physics` module (`BallPhysicsEngine`, `BallState`, `BallTrajectory`, `BounceEvent`, `BallProperties`, `EnvironmentConditions`, `SurfaceMaterials`, `SurfaceType`, `ContactRegime`) with 9D RK4 aerodynamics (quadratic drag with felt fuzz factor + Spindt Magnus lift), Coulomb Sliding/Rolling rebound physics across all padel court surfaces, and vectorized batch simulation.
- `padelkit.viz` module (`PadelVisualizer`, `MatchTimeline`, `FrameState`, `PlayerPose`, `H36M_JOINT_NAMES`) with an interactive Three.js 3D court studio, 9D physics telemetry HUD, Hawk-Eye bounce markers, CSV and **Universal Match Format (`.parquet`)** replay mode (`to_parquet()`, `from_parquet()`, `PadelVisualizer.from_parquet()`), 17-joint H36M 3D skeletal pose baking (`bake_skeletal_poses()`, `PlayerPose.from_world_keypoints_3d()`), real-time SSE streaming mode, Mixamo `.glb` skeletal animation library playback (`animation_library_dir` + `manifest.json` with `contact_swing_phase` synchronization), and computer vision render passes (RGB, Semantic Segmentation, Depth, and 17 Court Landmarks).
- Lossless `.to_dict()` / `.from_dict()` JSON serialization across all static domain entities (`Court`, `CourtDimensions`, `CourtLocation`, `EnvironmentConditions`, `BallProperties`, `SurfaceMaterials`, `Match`, `MatchConfiguration`, `Team`, `Player`, `ServingState`) embedded in the `padelkit_metadata` Parquet schema header.
- Zero-dependency SVG technical schematic generator (`scripts/generate_schematics.py`) and drift test suite (`tests/test_docs_schematics.py`) producing 10 paired light/dark vector diagrams (`docs/images/schematics/`) across court geometry, camera frustums/distortion, 9D ball aerodynamics/rebounds, and serving rotations.
- Contributor governance, automated version synchronization (`importlib.metadata`), documentation integrity test suite (`tests/test_version_and_docs.py`), `CONTRIBUTING.md`, GitHub PR/Issue templates, and PyPI release workflow (`.github/workflows/release.yml`).

## [0.0.1] - 2026-05-14

### Added
- Project initialization with `pyproject.toml` and CI via GitHub Actions.
- `padelkit.court` module with `Court`, `CourtDimensions`, `CourtLocation`, 17-point 2D/3D `CourtLandmark` model, and `CENTERED` / `CORNER_BASED` coordinate systems.
- `padelkit.scoring` module with `Match`, `MatchConfiguration`, `MatchScore`, `MatchScoreHistory`, `Team`, `Player`, `ServingState`, and `ServingEngine`.

[0.1.1]: https://github.com/padelkit/padelkit/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/padelkit/padelkit/compare/v0.0.1...v0.1.0
[0.0.1]: https://github.com/padelkit/padelkit/releases/tag/v0.0.1
