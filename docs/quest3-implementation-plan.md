# RuView Quest 3 — Tier B Implementation Plan

## Architecture Overview

```
ESP32-S3 nodes (battery, on walls)
    | UDP port 5005 (raw CSI frames)
    v
Sensing Server (RPi5 or PC, on LAN)
    | Rust: wifi-densepose-sensing-server
    | CSI processing -> NN inference -> 17 COCO keypoints
    | HTTPS + WSS (TLS required for Quest WebXR)
    v
Quest 3 Browser (WebXR immersive-ar)
    | Three.js + ARButton
    | Full-color passthrough + 3D overlays
    | Skeletons, vital signs, RF heatmap
```

**Key constraint:** Quest 3 cannot capture WiFi CSI (Qualcomm WCN6856, no CSI API, locked bootloader). It is a visualization-only client.

---

## Phase 1 — Server TLS + Static Serving (P0, ~7 hours)

### 1.1 Add TLS to Rust Sensing Server

**File: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/Cargo.toml`**

Add dependencies:
```toml
axum-server = { version = "0.7", features = ["tls-rustls"] }
rustls = "0.23"
rustls-pemfile = "2"
```

**File: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs`**

Add CLI args to `Args` struct:
```rust
#[arg(long, env = "SENSING_TLS_CERT")]
tls_cert: Option<PathBuf>,

#[arg(long, env = "SENSING_TLS_KEY")]
tls_key: Option<PathBuf>,
```

Conditional TLS bind: when `--tls-cert` and `--tls-key` are present, use `axum_server::bind_rustls()`. When absent, existing plain HTTP behavior is unchanged. Zero breaking changes.

Add CORS layer to both `ws_app` and `http_app`:
```rust
let cors = CorsLayer::new()
    .allow_origin(Any)
    .allow_methods(Any)
    .allow_headers(Any);
```

Add WebSocket frame decimation CLI arg:
```rust
#[arg(long, default_value = "1", env = "SENSING_WS_DECIMATION")]
ws_decimation: u32,
```

### 1.2 Self-Signed Certificate Script

**New file: `scripts/gen-certs.sh`**

Generates EC P-256 CA + server cert with SAN for `ruview.local`, `localhost`, and `192.168.0.0/16`. Quest browser accepts the cert after one-time "proceed anyway" warning.

### 1.3 Serve WebXR Static Files

Add fallback static file serving from `public/` directory at server root:
```rust
#[arg(long, default_value = "../../public")]
public_path: Option<PathBuf>,
```

Quest navigates to `https://ruview.local:8080/` and gets the WebXR page. Same-origin WSS at `/ws/sensing` eliminates CORS issues.

### 1.4 Dev Workflow Scripts

| Script | Purpose |
|--------|---------|
| `scripts/gen-certs.sh` | Generate self-signed TLS certs |
| `scripts/quest-dev.sh` | `adb reverse` port forwarding (USB dev, no TLS needed) |
| `scripts/start-tls-dev.sh` | Auto-gen certs + start server in TLS mode |

**Effort: 7 hours**

---

## Phase 2 — WebXR Frontend (P0, ~45 hours / 6 days)

### 2.1 File Structure

All new files under `ui/webxr/`:

```
ui/webxr/
  index.html              # Entry point, Three.js from CDN via importmap
  src/
    xr-scene-manager.js   # WebXR session, ARButton, render loop       (~180 lines)
    xr-skeleton-renderer.js # 17 joints + 16 bones, multi-person       (~300 lines)
    xr-vital-signs-hud.js  # Floating HR/BR/confidence panels          (~280 lines)
    xr-signal-field.js     # Floor heatmap from signal_field            (~200 lines)
    xr-sensor-nodes.js     # ESP32 node markers with labels             (~150 lines)
    xr-calibration.js      # Coordinate offset + localStorage           (~120 lines)
    xr-hud-controls.js     # In-AR control panel (calibrate, toggles)   (~200 lines)
    xr-app.js              # Top-level orchestrator                     (~250 lines)
```

### 2.2 WebXR Scene Architecture

- Reference space: `local-floor` (Y=0 at physical floor, matches WiFi coordinate convention)
- `ARButton.createButton(renderer, { requiredFeatures: ['local-floor'] })`
- Transparent scene background (passthrough shows through)
- No OrbitControls (headset drives camera via WebXRManager)
- `renderer.setAnimationLoop(callback)` for stereo rendering
- `renderer.xr.setFoveation(1.0)` for Quest 3 performance
- Single `AmbientLight(0xffffff, 0.6)`, no shadows

Dependencies (CDN, no build step):
```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.164.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.164.0/examples/jsm/"
  }
}
</script>
```

### 2.3 Skeleton Renderer

**17 COCO keypoints** as `SphereGeometry(0.025, 8, 8)` with `MeshBasicMaterial` (emissive, no lighting dependency). All joints share one geometry instance.

**16 bone segments** as single `LineSegments` with `BufferGeometry` (32 vertices = 16 pairs). One draw call for all bones.

Bone connectivity:
```
[5,6], [5,7], [7,9], [6,8], [8,10],  // shoulders + arms
[5,11], [6,12], [11,12],              // torso
[11,13], [13,15], [12,14], [14,16],   // legs
[0,1], [0,2], [1,3], [2,4]           // face
```

**Confidence color coding:**
| Range | Color | HSL |
|-------|-------|-----|
| >= 0.7 | Green #00ff66 | H=0.33 |
| 0.4-0.7 | Yellow #ffcc00 | H=0.17 |
| < 0.4 | Red #ff3344 | H=0.0 |

**Frame interpolation:** `currentPos.lerp(targetPos, 1 - Math.pow(0.001, delta))` bridges 2-10 Hz WebSocket to 72 Hz render.

**Multi-person:** `Map<string, SkeletonGroup>` keyed by person ID. Stale skeletons (no update for 3s) fade out and are removed. Max 6 concurrent.

### 2.4 Vital Signs HUD

Per-person floating panel 0.3m above head keypoint:
- Heart rate (BPM) with pulsing icon at detected frequency
- Breathing rate (BPM) with oscillating wave
- Confidence gauge (arc)
- Posture label (Standing/Sitting/Lying)

Rendered via `CanvasTexture` (256x128) on `PlaneGeometry(0.4, 0.2)`. Billboard: `panel.quaternion.copy(camera.quaternion)` each frame. Distance scaling: `scale = Math.max(1.0, distance * 0.5)`. Canvas redraws throttled to 4 Hz.

### 2.5 RF Signal Field Heatmap

Floor-plane `PlaneGeometry` at Y=0.005m with custom `ShaderMaterial`:
- Input: 20x20 `DataTexture` from `signal_field.values`
- Fragment shader: bilinear interpolation + blue-cyan-green-yellow-red heatmap
- Opacity: 35% transparent so real floor shows through
- Updates at WebSocket frame rate

### 2.6 Sensor Node Markers

Each ESP32 node: `SphereGeometry(0.05)` + `PointLight(color, 0.3, 2.0)` for glow + label `Sprite` with `CanvasTexture` showing `Node {id} | {rssi} dBm`.

### 2.7 Coordinate Calibration

**Manual flow (MVP):**
1. User stands at WiFi origin (center of ESP32 cluster)
2. Presses "Calibrate" button in AR HUD
3. System records XR headset position as offset
4. All WiFi keypoints translated: `xr_pos = wifi_pos + offset`

Both coordinate systems use Y-up, meters, right-handed. Only translation needed (no axis rotation). Optional yaw rotation for rooms where WiFi axes don't align with user's facing direction.

Calibration persisted in `localStorage` keyed by room (set of node IDs).

Transform function:
```javascript
function transformWifiToXR(wifiPoint, calibration) {
    const cos = Math.cos(calibration.yawRotation);
    const sin = Math.sin(calibration.yawRotation);
    return {
        x: wifiPoint.x * cos - wifiPoint.z * sin + calibration.offsetX,
        y: wifiPoint.y,
        z: wifiPoint.x * sin + wifiPoint.z * cos + calibration.offsetZ
    };
}
```

**Automatic Procrustes alignment (stretch goal):** Cross-correlate Quest 3 `XR_FB_BODY_TRACKING` skeleton with WiFi CSI skeleton via SVD to find optimal rotation + translation.

### 2.8 Implementation Priority

| Priority | Component | Hours | Milestone |
|----------|-----------|-------|-----------|
| Phase 2a | Scene manager + index.html | 4 | Passthrough with empty scene |
| Phase 2a | Signal field heatmap | 5 | WiFi energy visible on floor |
| Phase 2a | Sensor node markers | 3 | ESP32 positions in AR |
| Phase 2a | Calibration | 4 | Room alignment works |
| Phase 2a | App orchestrator | 4 | All wired to WebSocket |
| Phase 2b | Skeleton renderer | 8 | People visible through walls |
| Phase 2b | Vital signs HUD | 6 | HR/BR floating above skeletons |
| Phase 2c | HUD controls | 5 | In-AR settings panel |
| Phase 2c | Performance + testing | 6 | 72fps stable on Quest |

**Phase 2a milestone:** User sees WiFi heatmap on floor + ESP32 nodes in AR.
**Phase 2b milestone:** Skeletons through walls with vital signs.
**Phase 2c milestone:** Production-quality experience.

---

## Phase 3 — Expo Mobile App for Quest 3 (P1, ~5 days)

### 3.1 app.json Changes

```json
{
  "expo": {
    "name": "RuView",
    "slug": "ruview",
    "orientation": "landscape",
    "android": {
      "package": "com.ruview.quest3",
      "compileSdkVersion": 34,
      "targetSdkVersion": 33,
      "minSdkVersion": 31,
      "permissions": [
        "android.permission.INTERNET",
        "android.permission.ACCESS_WIFI_STATE",
        "android.permission.ACCESS_NETWORK_STATE"
      ]
    }
  }
}
```

### 3.2 eas.json Build Profiles

```json
{
  "build": {
    "quest3": {
      "distribution": "internal",
      "android": { "buildType": "apk" },
      "env": { "EXPO_PUBLIC_QUEST_MODE": "true" }
    },
    "quest3-dev": {
      "developmentClient": true,
      "distribution": "internal",
      "android": { "buildType": "apk" },
      "env": { "EXPO_PUBLIC_QUEST_MODE": "true" }
    }
  }
}
```

### 3.3 New Files

| File | Purpose |
|------|---------|
| `ui/mobile/src/screens/XRScreen/index.tsx` | Full-screen WebView loading WebXR page from server |
| `ui/mobile/src/utils/questDetect.ts` | Detect Quest 3 via manufacturer/model/env |
| `ui/mobile/src/hooks/useQuestLayout.ts` | Quest-aware layout (1024x640 landscape) |
| `ui/mobile/src/screens/SettingsScreen/CalibrationInputs.tsx` | X/Y/Z offset inputs |
| `ui/mobile/src/screens/SettingsScreen/FrameRatePicker.tsx` | 10/15/30 fps selector |

### 3.4 Modified Files

| File | Change |
|------|--------|
| `ui/mobile/src/navigation/RootNavigator.tsx` | Add native stack with MainTabs + XRMode |
| `ui/mobile/src/navigation/types.ts` | Add XRMode to RootStackParamList |
| `ui/mobile/src/stores/settingsStore.ts` | Add calibrationOffset, xrFrameRate |
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | Add XR Calibration + Frame Rate cards |
| `ui/mobile/src/screens/LiveScreen/index.tsx` | Add "Enter XR" button (Quest-only) |
| `ui/mobile/package.json` | Add @react-navigation/native-stack, expo-screen-orientation |

### 3.5 New Dependencies

```json
{
  "@react-navigation/native-stack": "^7.3.10",
  "expo-screen-orientation": "~8.1.0"
}
```

### 3.6 Build and Sideload

```bash
cd ui/mobile
eas build --profile quest3 --platform android
adb install ./build/ruview-quest3.apk
```

### 3.7 Key Risk

Android System WebView (used by react-native-webview) may NOT support WebXR `immersive-ar`. Only the Meta Quest Browser fully supports it. Mitigation: the XR screen detects this and opens the URL in Quest Browser via `Linking.openURL()` instead.

---

## Phase 4 — RPi5 Deployment (P1, ~5 hours)

### 4.1 Cross-Compilation

```bash
# Install cross tool
cargo install cross --git https://github.com/cross-rs/cross

# Build for RPi5
cross build --release --target aarch64-unknown-linux-gnu \
  -p wifi-densepose-sensing-server
```

### 4.2 New Files

| File | Purpose |
|------|---------|
| `scripts/build-rpi5.sh` | Cross-compile script |
| `config/ruview-sensing.service` | Systemd service for auto-start |
| `config/ruview.avahi.service` | mDNS advertisement as `ruview.local` |
| `config/Dockerfile.rpi5` | Docker image for RPi5 ARM64 |

### 4.3 Deployment

```bash
# On RPi5
sudo cp ruview-sensing.service /etc/systemd/system/
sudo systemctl enable --now ruview-sensing
sudo hostnamectl set-hostname ruview
```

Quest 3 navigates to `https://ruview.local:8080/` — mDNS resolves automatically.

---

## Phase 5 — Testing (P0-P1, ~40 hours)

### 5.1 Unit Tests (Jest, no hardware)

| ID | Test | File |
|----|------|------|
| UT-01 | Transform identity (uncalibrated) | `ui/tests/unit/calibration.test.js` |
| UT-02 | Transform translation only | Same |
| UT-03 | Transform with 90deg yaw rotation | Same |
| UT-04 | Transform combined translation + rotation | Same |
| UT-05 | Y passthrough (always unchanged) | Same |
| UT-09 | SensingFrame JSON parsing | `ui/tests/unit/sensing-parser.test.js` |
| UT-10 | COCO skeleton connectivity (16 edges, indices 0-16) | `ui/tests/unit/skeleton.test.js` |
| UT-11 | Vital signs HUD text formatting | `ui/tests/unit/hud-format.test.js` |
| UT-12 | Multi-person lifecycle (create/update/remove) | `ui/tests/unit/body-model-manager.test.js` |

### 5.2 Integration Tests (Playwright, desktop browser)

| ID | Test | Pass Criteria |
|----|------|---------------|
| IT-01 | WebSocket connects | Connected within 5s |
| IT-03 | Skeleton renders from mock data | 17 joints + 16 bones visible |
| IT-04 | Multi-person (3 simultaneous) | 3 separate skeleton groups |
| IT-05 | Frame rate under load | >= 30fps on desktop |
| IT-06 | WebSocket reconnection | Reconnects within 10s |

### 5.3 Device Tests (Manual, Quest 3)

| ID | Test | Pass Criteria |
|----|------|---------------|
| DT-01 | WebXR passthrough activates | Passthrough visible, no black screen |
| DT-02 | Skeleton renders in AR | Visible floating in room |
| DT-03 | Head tracking stability | Skeleton stays anchored when turning head |
| DT-04 | Manual calibration | Skeleton aligns to real room position |
| DT-07 | Performance | 72fps maintained for 60s |

### 5.4 Quality Gates

| Phase | Pass Criteria |
|-------|---------------|
| 1. Browser Desktop | WS connects, skeleton renders, 30fps, unit tests pass |
| 2. Quest Flat | Same page loads in Quest browser (2D tab) |
| 3. Quest XR | Immersive-ar with passthrough, skeleton anchored, 72fps |
| 4. Calibrated | Skeleton position within +/-0.5m of real person |

### 5.5 E2E Acceptance

| Test | Full Chain | Target |
|------|-----------|--------|
| Person enters room | ESP32 -> Server -> Quest | Skeleton appears within 2s |
| Through-wall | Person behind drywall | Skeleton visible at correct position |
| Vital signs | Person stands still 30s | BR: 12-20, HR: 50-100 displayed |
| Latency | Physical motion to rendered skeleton | < 500ms |

---

## Total Effort Summary

| Phase | Effort | Priority |
|-------|--------|----------|
| 1. Server TLS + Static Serving | 7 hours | P0 |
| 2. WebXR Frontend | 45 hours (~6 days) | P0 |
| 3. Expo Mobile App | 5 days | P1 |
| 4. RPi5 Deployment | 5 hours | P1 |
| 5. Testing | 40 hours (~5 days) | P0-P1 |
| **Total** | **~19 working days** | |

### Critical Path (fastest to first demo)

```
Day 1:    Server TLS + cert generation + static serving
Day 2-3:  WebXR scene manager + signal field + sensor nodes + calibration
Day 4-5:  Skeleton renderer (the main visual)
Day 6:    Vital signs HUD
Day 7:    Quest 3 device testing + performance tuning
```

**First demo on Quest 3 by end of Day 3** (heatmap + sensor nodes in passthrough).
**Full skeleton demo by end of Day 5.**

---

## Novel Research Angle

Quest 3's `XR_FB_BODY_TRACKING` provides camera-based skeleton from the headset cameras. When a user is in view, cross-correlate it with the WiFi CSI skeleton for:
- **Ground-truth calibration** (automatic Procrustes alignment, no external mocap)
- **Accuracy benchmarking** (real-time comparison of WiFi vs vision skeletons)
- **Sensor fusion** (combine both for higher accuracy when line-of-sight exists)

This combination has never been published — RuView + Quest 3 would be a first.

---

## File Manifest

### New Files (23)

| File | Type |
|------|------|
| `ui/webxr/index.html` | WebXR entry point |
| `ui/webxr/src/xr-scene-manager.js` | Scene bootstrap |
| `ui/webxr/src/xr-skeleton-renderer.js` | Skeleton rendering |
| `ui/webxr/src/xr-vital-signs-hud.js` | Vital signs panels |
| `ui/webxr/src/xr-signal-field.js` | RF heatmap |
| `ui/webxr/src/xr-sensor-nodes.js` | ESP32 markers |
| `ui/webxr/src/xr-calibration.js` | Coordinate calibration |
| `ui/webxr/src/xr-hud-controls.js` | In-AR controls |
| `ui/webxr/src/xr-app.js` | Orchestrator |
| `ui/mobile/src/screens/XRScreen/index.tsx` | XR mode screen |
| `ui/mobile/src/utils/questDetect.ts` | Quest detection |
| `ui/mobile/src/hooks/useQuestLayout.ts` | Quest layout hook |
| `ui/mobile/src/screens/SettingsScreen/CalibrationInputs.tsx` | Calibration UI |
| `ui/mobile/src/screens/SettingsScreen/FrameRatePicker.tsx` | FPS picker |
| `ui/tests/unit/calibration.test.js` | Calibration math tests |
| `ui/tests/unit/sensing-parser.test.js` | Frame parsing tests |
| `ui/tests/unit/skeleton.test.js` | Connectivity tests |
| `ui/tests/unit/hud-format.test.js` | HUD formatting tests |
| `scripts/gen-certs.sh` | TLS cert generation |
| `scripts/quest-dev.sh` | ADB reverse setup |
| `scripts/start-tls-dev.sh` | One-command dev startup |
| `scripts/build-rpi5.sh` | RPi5 cross-compile |
| `config/ruview-sensing.service` | Systemd service |

### Modified Files (8)

| File | Change |
|------|--------|
| `rust-port/.../sensing-server/Cargo.toml` | Add axum-server, rustls |
| `rust-port/.../sensing-server/src/main.rs` | TLS args, CORS, static serving, decimation |
| `ui/mobile/app.json` | Landscape, SDK 31+, permissions |
| `ui/mobile/package.json` | New deps + build scripts |
| `ui/mobile/src/navigation/RootNavigator.tsx` | Add stack with XRMode |
| `ui/mobile/src/navigation/types.ts` | Add XRMode param |
| `ui/mobile/src/stores/settingsStore.ts` | Add calibration + frame rate |
| `ui/mobile/src/screens/LiveScreen/index.tsx` | Add "Enter XR" button |
