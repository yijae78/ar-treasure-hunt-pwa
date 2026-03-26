# Web AR Framework & iOS Compatibility Validation Report

**Author**: @ar-researcher (Step 1 — AR Treasure Hunt PWA Workflow)
**Date**: 2026-03-26
**Purpose**: Validate web-based AR frameworks for a location-based AR treasure hunt PWA that must work on BOTH iOS Safari AND Android Chrome.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Framework Evaluation Matrix](#2-framework-evaluation-matrix)
3. [iOS Safari WebXR Limitation](#3-ios-safari-webxr-limitation)
4. [Technical Validation](#4-technical-validation)
5. [Recommended Tech Stack](#5-recommended-tech-stack)
6. [Proof-of-Concept Code](#6-proof-of-concept-code)
7. [Risk Assessment & Mitigations](#7-risk-assessment--mitigations)
8. [Sources](#8-sources)

---

## 1. Executive Summary

Building a location-based AR treasure hunt PWA that works on both iOS Safari and Android Chrome is **feasible but requires careful framework selection**. The primary challenge is that **iOS Safari does NOT support the WebXR Device API** for immersive-ar sessions on iPhones/iPads. This eliminates any framework that depends solely on WebXR for AR rendering.

**Key Finding**: The recommended approach is **LocAR.js + Three.js**, which bypasses the WebXR limitation entirely by using the Geolocation API, DeviceOrientation API, and getUserMedia for camera access -- all of which ARE supported on iOS Safari (with permission handling).

**Critical Risk**: iOS Safari PWAs in standalone mode have persistent camera permission issues (WebKit Bug #215884). The recommended mitigation is to run the app in Safari browser mode rather than standalone PWA mode, or accept repeated permission prompts.

---

## 2. Framework Evaluation Matrix

### 2.1 Comparison Table

| Framework | Version | License | iOS Safari | Android Chrome | Location-Based AR | 3D Model Support | Community | Last Updated |
|-----------|---------|---------|------------|----------------|-------------------|-------------------|-----------|--------------|
| **LocAR.js** | 0.1.8 | MIT | Yes (with fixes) | Yes | **Native** (primary purpose) | Yes (Three.js) | Growing (123 commits) | Dec 2025 |
| **AR.js** | 3.4.8 | MIT + LGPLv3 | Partial | Yes | Yes (via A-Frame) | Yes (A-Frame/Three.js) | Mature (5.9k stars, 225 open issues) | Feb 2025 |
| **8th Wall** | Open Source (post-Feb 2026) | Binary license + MIT | Yes | Yes | Yes (SLAM + VPS*) | Yes | Transitioning (hosted shutdown Feb 2026) | Feb 2026 |
| **MindAR.js** | Latest | MIT | Partial (reported issues) | Yes | **No** (image/face tracking only) | Yes (A-Frame/Three.js) | Active (2.7k stars) | Jan 2024 |
| **Three.js** | r175 (0.175.0) | MIT | Yes (WebGL2 since iOS 15) | Yes | No (rendering only) | Yes (GLTFLoader) | Very Active (100k+ stars) | 2026 |
| **A-Frame** | 1.7.1 | MIT | Yes | Yes | Via AR.js plugin | Yes (built on Three.js) | Stable (16k+ stars) | 2025 |
| **Zappar** | SDK | Commercial | Yes (iOS 11.3+) | Yes | World tracking (SLAM) | Yes | Commercial support | Active |
| **model-viewer** | Latest | Apache 2.0 | Yes (Quick Look) | Yes (Scene Viewer) | No | Yes (glTF/GLB/USDZ) | Google-backed | Active |

*Note: 8th Wall's VPS/Geospatial features (Niantic Lightship) are **NOT** included in the open-source release. They will be fully unavailable after Feb 2027.

### 2.2 Detailed Framework Analysis

#### LocAR.js (RECOMMENDED)

- **Repository**: https://github.com/AR-js-org/locar.js
- **Version**: 0.1.8 (released Dec 16, 2025)
- **License**: MIT
- **What it does**: Standalone location-based AR library built on Three.js. Converts GPS coordinates to 3D world positions and overlays them on the camera feed.
- **iOS Safari Status**: **Supported** -- "It should now work on Chrome and Safari on iOS as well as Android, due to a number of recent iOS fixes by project contributors." (README)
- **iOS Fix History**: Issue #7 reported iOS not working (March 2025); fixed in v0.1.0 by porting DeviceOrientationEvent.requestPermission() handling from AR.js PR #659.
- **Dependencies**: Three.js ^0.175.0
- **Build Tool**: Vite
- **Known Limitations**:
  - Firefox not supported (Device Orientation API incomplete)
  - Some devices may have miscalibrated sensors affecting compass accuracy
  - Model drift reported during device rotation (Issue #18); mitigated with smoothingFactor parameter

#### AR.js (Original)

- **Repository**: https://github.com/AR-js-org/AR.js
- **Version**: 3.4.8
- **License**: MIT (AR.js code) + LGPLv3 (artoolkit5-js)
- **What it does**: Full-featured web AR supporting image tracking, marker tracking, and location-based AR via A-Frame integration.
- **iOS Safari Status**: Location-based AR works but with caveats. The AR.js org now recommends using LocAR.js for location-based features as it receives more frequent updates and iOS fixes.
- **Community**: 5.9k GitHub stars, 998 forks, 225 open issues, 14 open PRs
- **Note**: Requires A-Frame 1.6.0 for v3.4.7+. Location-based AR does NOT work on Firefox.

#### 8th Wall (Post-Shutdown Open Source)

- **Website**: https://8thwall.org
- **Status**: Hosted platform retired Feb 28, 2026. Now free and open source.
- **License**: XR Engine distributed as binary under limited use license (commercial use permitted). Utilities are MIT.
- **What it does**: Powerful WebAR platform with SLAM tracking, world tracking, image targets, face effects.
- **iOS Safari Status**: Previously fully supported (their proprietary SLAM engine bypasses WebXR).
- **Critical Warning**: Niantic Spatial VPS, Lightship Maps, and Geospatial Browser are **NOT** part of the open-source release. Hosted projects locked after Feb 2026; remain live until Feb 2027 but cannot be edited.
- **Assessment for this project**: While the XR Engine binary is powerful, the loss of VPS/geospatial features and uncertain future maintenance make it a risky choice for a new project. The binary's limited license and lack of full source code access are additional concerns.

#### MindAR.js

- **Repository**: https://github.com/hiukim/mind-ar-js
- **Version**: Latest (last major commit Jan 2024)
- **License**: MIT
- **What it does**: Web AR with image tracking and face tracking using TensorFlow.js.
- **iOS Safari Status**: Reported compatibility issues; "Sometimes the AR does not load within the Safari browser."
- **Location-Based AR**: **NOT SUPPORTED** -- MindAR is designed for image tracking and face tracking only.
- **Assessment**: Not suitable as the primary framework for this project (no location-based AR), but could be used as a supplementary tool for image-based treasure clues.

#### Three.js (Rendering Engine)

- **Repository**: https://github.com/mrdoob/three.js
- **Version**: r175 (0.175.0)
- **License**: MIT
- **What it does**: General-purpose 3D rendering library for the web using WebGL/WebGPU.
- **iOS Safari Status**: WebGL2 fully supported since Safari 15 (iOS 15, Sep 2021). WebGPU support added in Safari 26 (Sep 2025).
- **Role**: Not an AR framework itself, but the rendering engine used by LocAR.js and AR.js. Essential for loading and displaying 3D treasure models.
- **GLTFLoader**: Built-in support for loading glTF/GLB 3D models with animations.

---

## 3. iOS Safari WebXR Limitation

### 3.1 The Core Problem

**iOS Safari does NOT support the WebXR Device API for immersive-ar sessions on iPhones or iPads.**

| Platform | WebXR immersive-ar | WebXR immersive-vr | Status |
|----------|-------------------|--------------------|---------|
| iOS Safari (all versions through 26.4) | NOT supported | NOT supported | No feature flag available |
| Android Chrome 79+ | Partial support | Partial support | Enabled by default |
| Apple Vision Pro Safari | NOT supported | Experimental (flag required) | VR only |
| Desktop Chrome/Edge 79+ | Partial support | Partial support | Enabled by default |

Source: [Can I Use - WebXR Device API](https://caniuse.com/webxr) -- Global support at 77.9%, but iOS Safari shows 0% support across all tested versions (3.2-26.4).

Apple has shown **no public roadmap** for adding WebXR AR support to iOS Safari. The Apple Developer Forums thread (thread/756850) confirms this remains unsupported.

### 3.2 What DOES Work on iOS Safari

The following Web APIs are available on iOS Safari and can be used to build AR experiences **without** WebXR:

| API | iOS Safari Support | Min iOS Version | Permission Required | Notes |
|-----|-------------------|-----------------|---------------------|-------|
| **Geolocation API** | Yes | iOS 3+ | Yes (one-time prompt) | `enableHighAccuracy: true` recommended; HTTPS required |
| **DeviceOrientationEvent** | Yes | iOS 13+ (requestPermission) | Yes (user gesture required) | Must call `DeviceOrientationEvent.requestPermission()` on a user gesture (tap/click) |
| **DeviceMotionEvent** | Yes | iOS 13+ (requestPermission) | Yes (user gesture required) | Same permission model as DeviceOrientation |
| **getUserMedia (Camera)** | Yes | iOS 11+ (Safari), iOS 14.3+ (WKWebView) | Yes (per-session in PWA) | Repeated prompts in standalone PWA mode (WebKit Bug #215884) |
| **WebGL 2.0** | Yes | iOS 15+ (Safari 15, natively enabled) | No | Disabled by default on iOS 12-14 (can enable in Experimental Features) |
| **WebGPU** | Yes | iOS 18+ (Safari 26, Sep 2025) | No | Newest rendering API; Three.js auto-fallback to WebGL2 for older devices |

### 3.3 iOS Permission Flow Details

#### DeviceOrientationEvent.requestPermission() (Critical for AR compass)

```javascript
// MUST be called from a user gesture (click/tap handler)
// Will FAIL if called outside user gesture context
button.addEventListener('click', async () => {
  if (typeof DeviceOrientationEvent.requestPermission === 'function') {
    // iOS 13+ path
    const permission = await DeviceOrientationEvent.requestPermission();
    if (permission === 'granted') {
      window.addEventListener('deviceorientation', handleOrientation);
    }
  } else {
    // Android / non-iOS path -- no permission needed
    window.addEventListener('deviceorientation', handleOrientation);
  }
});
```

**Key constraints**:
- `requestPermission()` is **only** available on iOS 13+
- Must be triggered by a **user gesture** (click, tap) -- cannot be called on page load
- Once granted, the permission persists for the page session
- If denied, user must go to Settings > Safari > Motion & Orientation Access to re-enable

#### Camera (getUserMedia) in PWA Context

**Known iOS PWA Issue**: Camera permissions are NOT persisted in standalone PWA mode. Users face repeated permission prompts every time they access the camera. This is documented in WebKit Bug #215884 (open since 2020, still unresolved as of 2026).

**Workarounds**:
1. **Recommended**: Do NOT use `apple-mobile-web-app-capable` meta tag. Let the app run inside Safari (still accessible from Home Screen) where permissions persist better.
2. **Alternative**: Accept the repeated prompts -- users tap "Allow" each time.
3. **Not Recommended**: Instruct users to grant blanket camera access to Safari in iOS Settings (security risk).

#### Geolocation

```javascript
// Standard Geolocation API -- works identically on iOS and Android
navigator.geolocation.watchPosition(
  (position) => {
    const { latitude, longitude, accuracy } = position.coords;
    // accuracy is in meters (95% confidence)
    // Typical outdoor GPS: 3-10m accuracy
  },
  (error) => console.error(error),
  {
    enableHighAccuracy: true,  // Use GPS chip (not WiFi/Cell)
    timeout: 10000,
    maximumAge: 0
  }
);
```

**iOS-specific notes**:
- iOS 14+ allows users to share "approximate" vs "precise" location
- `enableHighAccuracy: true` on iOS may cause initial delays or timeout before returning position
- HTTPS required on both platforms

### 3.4 How LocAR.js Bypasses WebXR

LocAR.js does **not** use WebXR at all. Instead, it combines:

1. **Camera**: `getUserMedia({ video: { facingMode: 'environment' } })` to get rear camera feed
2. **GPS**: `navigator.geolocation.watchPosition()` to track user position
3. **Orientation**: `DeviceOrientationEvent` (with `requestPermission()` on iOS) for compass heading
4. **Rendering**: Three.js WebGL to overlay 3D objects on the camera texture
5. **Projection**: Custom Spherical Mercator projection to convert GPS lat/lon to Three.js world coordinates

This architecture works on **any browser** that supports these standard Web APIs -- including iOS Safari.

---

## 4. Technical Validation

### 4.1 3D Model Formats

#### glTF/GLB Support on iOS Safari

| Feature | iOS Safari (WebGL2) | Android Chrome | Notes |
|---------|-------------------|----------------|-------|
| glTF 2.0 loading | Yes | Yes | Via Three.js GLTFLoader |
| GLB (binary) loading | Yes | Yes | Single-file, preferred for web |
| Skeletal animation | Yes | Yes | Bones, joints, skinning |
| Morph targets | Yes | Yes | Blend shapes for facial expressions |
| PBR materials | Yes | Yes | Metallic-roughness workflow |
| Draco compression | Yes | Yes | ~60% size reduction, JS decode required |
| MeshOpt compression | Yes | Yes | Faster decode than Draco, ~50% reduction |
| KTX2 texture compression | Yes | Yes | GPU-compressed textures for mobile |

#### File Size Guidelines for Mobile AR

| Category | Recommended Limit | Notes |
|----------|------------------|-------|
| Single model file | < 5 MB (GLB) | After Draco/MeshOpt compression |
| Total scene assets | < 10 MB | All models + textures combined |
| Individual texture | < 1024x1024 px | Power-of-2 dimensions for WebGL |
| Polygon count per model | 5,000 - 20,000 triangles | Balance quality vs. performance |
| Total scene polygons | < 100,000 triangles | Maximum for smooth mobile rendering |
| Animation clip | < 30 seconds | Looping animations preferred |

#### Treasure Model Recommendations

For a treasure hunt PWA, treasure models should be:
- **Format**: GLB (binary glTF) -- single file, efficient loading
- **Size**: 2-5 MB each after compression
- **Polygons**: 5,000-15,000 triangles per treasure model
- **Textures**: 512x512 or 1024x1024, compressed with KTX2
- **Animations**: Simple idle animations (floating, rotating, glowing) using skeletal or morph targets

### 4.2 Device Sensor Access

#### Permission Flow Comparison

| Sensor | iOS Safari (in-browser) | iOS Safari (PWA standalone) | Android Chrome | Android Chrome (PWA) |
|--------|------------------------|---------------------------|----------------|---------------------|
| **GPS** | Prompt once, persisted | Prompt once, persisted | Prompt once, persisted | Prompt once, persisted |
| **Camera** | Prompt once, persisted | Prompt **every session** (Bug #215884) | Prompt once, persisted | Prompt once, persisted |
| **DeviceOrientation** | Prompt once per page (user gesture) | Prompt once per page (user gesture) | No prompt needed | No prompt needed |
| **DeviceMotion** | Prompt once per page (user gesture) | Prompt once per page (user gesture) | No prompt needed | No prompt needed |

**Recommendation**: For iOS, run the app in Safari browser mode (not standalone PWA) to avoid repeated camera permission prompts. Use `display: "browser"` in the web app manifest instead of `display: "standalone"`.

#### Sensor Accuracy

| Sensor | Typical Accuracy | Notes |
|--------|-----------------|-------|
| GPS (outdoor) | 3-10 meters | Both platforms with `enableHighAccuracy: true` |
| GPS (indoor/urban) | 10-50 meters | Degraded by buildings, trees |
| Compass (magnetometer) | +/- 5-15 degrees | Varies by device calibration; affected by metal/electronics nearby |
| Accelerometer | High | Sufficient for tilt detection |

**Implication for treasure placement**: Treasures should have a "capture radius" of at least 10-15 meters to account for GPS inaccuracy. Visual indicators (distance display, directional arrow) should guide users to the approximate area.

### 4.3 Performance Targets

| Metric | Target | Minimum | Notes |
|--------|--------|---------|-------|
| Frame rate | 60 fps | 30 fps | Camera feed + 3D overlay |
| Initial load time | < 3 seconds | < 5 seconds | Over 4G/LTE connection |
| Model load time | < 1 second | < 2 seconds | Per treasure model (cached) |
| GPS update frequency | 1 Hz | 0.5 Hz | `watchPosition` interval |
| Battery drain | < 15%/hour | < 25%/hour | Camera + GPS + rendering active |
| Memory usage | < 150 MB | < 256 MB | Total web app memory |

#### Performance Optimization Strategies

1. **Lazy-load 3D models**: Only load treasure models when user is within 50m of a treasure location
2. **LOD (Level of Detail)**: Use simplified models at distance, detailed models up close
3. **Texture atlasing**: Combine multiple textures into single atlas to reduce draw calls
4. **GPS throttling**: Reduce GPS polling frequency when user is stationary
5. **Camera resolution**: Use 720p camera feed instead of 1080p to reduce GPU load
6. **Object pooling**: Reuse Three.js objects instead of creating/destroying
7. **Frustum culling**: Three.js built-in -- only render objects in camera view
8. **Pause when backgrounded**: Stop camera, GPS, and rendering when app is not visible

### 4.4 Minimum Device Requirements

| Requirement | iOS | Android | Notes |
|-------------|-----|---------|-------|
| **OS Version** | iOS 15+ | Android 8.0+ (API 26) | For WebGL2 + all required APIs |
| **Browser** | Safari 15+ | Chrome 79+ | Other Chromium browsers also work |
| **GPU** | Apple A9+ (iPhone 6s+) | Adreno 330+ / Mali-T760+ | WebGL2 capable |
| **RAM** | 2 GB+ | 3 GB+ | For camera + 3D rendering |
| **Sensors** | GPS, accelerometer, gyroscope, magnetometer | GPS, accelerometer, gyroscope, magnetometer | All required for location AR |
| **Camera** | Rear-facing | Rear-facing | getUserMedia with facingMode: environment |
| **Connection** | HTTPS required | HTTPS required | For Geolocation and getUserMedia APIs |

**Practical device floor**: iPhone 6s (2015) / mid-range Android from 2018+. This covers the vast majority of devices in active use in 2026.

---

## 5. Recommended Tech Stack

### 5.1 Primary Stack (Location-Based AR)

| Layer | Technology | Version | Role |
|-------|-----------|---------|------|
| **AR Engine** | LocAR.js | 0.1.8+ | GPS-to-3D coordinate mapping, camera feed, device orientation |
| **3D Rendering** | Three.js | r175+ (0.175.0) | Scene graph, WebGL2 rendering, lighting, animations |
| **3D Model Loading** | Three.js GLTFLoader | (bundled with Three.js) | Load GLB treasure models with animations |
| **Build Tool** | Vite | 5.x+ | Fast HMR development, optimized production builds |
| **Package Manager** | npm | Latest | Dependency management |

### 5.2 Fallback Strategy

For devices that cannot handle 3D rendering or lack required sensors:

| Scenario | Fallback |
|----------|----------|
| No WebGL2 support (iOS < 15) | 2D map-based treasure hunt using Leaflet.js or Google Maps |
| No DeviceOrientation | Map-only mode with distance indicators (no AR camera overlay) |
| No camera access | Map view with proximity alerts (vibration + sound) |
| Low GPU / battery saver mode | Reduce to 2D sprite overlays instead of 3D models |
| Desktop browser | Map-only interface (no AR) |

### 5.3 Cost Analysis

| Component | Cost | License |
|-----------|------|---------|
| LocAR.js | Free | MIT |
| Three.js | Free | MIT |
| Vite | Free | MIT |
| GLB 3D Models | Free (Sketchfab CC0) or $5-50/model | Varies |
| HTTPS Hosting | Free (GitHub Pages, Cloudflare Pages, Vercel) | N/A |
| GPS/Maps API | Free (no external API needed -- browser Geolocation API) | N/A |
| **Total** | **$0** (using free 3D models and hosting) | **All MIT** |

**Comparison with Commercial Alternatives**:

| Solution | Monthly Cost | Notes |
|----------|-------------|-------|
| LocAR.js + Three.js | $0 | Fully open source, self-hosted |
| 8th Wall (pre-shutdown) | Was $700/month per project | Now free but XR Engine is binary-only, no VPS |
| Zappar | ~$240/month (Pro), 12k views/year | Commercial support, but per-view limits |
| 8th Wall (post-Feb 2026) | $0 | Free binary, but no geospatial/VPS features, uncertain maintenance |

**Verdict**: The open-source stack (LocAR.js + Three.js) is the clear winner for this project -- zero cost, MIT licensed, actively maintained, and specifically designed for the location-based AR use case.

### 5.4 Why NOT Other Frameworks

| Framework | Reason for Exclusion |
|-----------|---------------------|
| **8th Wall (open source)** | XR Engine is binary-only (not true open source); VPS/geospatial removed; uncertain community maintenance post-Niantic |
| **MindAR.js** | No location-based AR support; designed for image/face tracking only |
| **AR.js (main repo)** | LocAR.js is the recommended successor for location-based AR; AR.js has 225 open issues and less frequent updates for location features |
| **Zappar** | Commercial pricing with per-view limits; no location-based AR (only SLAM world tracking) |
| **WebXR-dependent solutions** | iOS Safari has 0% WebXR support; eliminates any framework requiring WebXR |
| **A-Frame (standalone)** | Good for declarative HTML-based AR, but LocAR.js provides more control and better iOS fixes for programmatic Three.js integration |

---

## 6. Proof-of-Concept Code

### 6.1 Complete Minimal Example: Location-Based AR Treasure

This example demonstrates:
- Initializing camera + GPS on both iOS Safari and Android Chrome
- Handling iOS DeviceOrientationEvent.requestPermission()
- Placing a 3D GLB model at a GPS coordinate
- Loading a 3D treasure model with animation

#### Project Structure

```
ar-treasure-poc/
  package.json
  index.html
  src/
    main.js
  public/
    models/
      treasure-chest.glb    (your 3D model)
```

#### package.json

```json
{
  "name": "ar-treasure-poc",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite dev --https",
    "build": "vite build",
    "preview": "vite preview --https"
  },
  "dependencies": {
    "locar": "^0.1.8",
    "three": "^0.175.0"
  },
  "devDependencies": {
    "vite": "^5.4.8",
    "@vitejs/plugin-basic-ssl": "^1.1.0"
  }
}
```

#### vite.config.js

```javascript
import { defineConfig } from 'vite';
import basicSsl from '@vitejs/plugin-basic-ssl';

export default defineConfig({
  plugins: [basicSsl()],  // HTTPS required for Geolocation + Camera
  server: {
    https: true,
    host: true  // Allow access from mobile devices on LAN
  }
});
```

#### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>AR Treasure Hunt - POC</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { overflow: hidden; background: #000; }
    canvas { display: block; }

    #start-button {
      position: fixed;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      z-index: 1000;
      padding: 20px 40px;
      font-size: 24px;
      background: #4CAF50;
      color: white;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      font-weight: bold;
    }
    #start-button:active { background: #388E3C; }

    #status {
      position: fixed;
      top: 10px; left: 10px;
      z-index: 999;
      background: rgba(0,0,0,0.7);
      color: #0f0;
      padding: 10px;
      border-radius: 8px;
      font-family: monospace;
      font-size: 12px;
      max-width: 300px;
    }

    #distance-display {
      position: fixed;
      bottom: 30px; left: 50%;
      transform: translateX(-50%);
      z-index: 999;
      background: rgba(0,0,0,0.8);
      color: white;
      padding: 15px 30px;
      border-radius: 20px;
      font-family: sans-serif;
      font-size: 18px;
      text-align: center;
    }
  </style>
</head>
<body>
  <!-- Start button: REQUIRED for iOS DeviceOrientation permission (user gesture) -->
  <button id="start-button">Start AR Treasure Hunt</button>

  <div id="status" style="display:none;">
    <div>GPS: <span id="gps-status">Waiting...</span></div>
    <div>Orientation: <span id="orientation-status">Waiting...</span></div>
    <div>Camera: <span id="camera-status">Waiting...</span></div>
    <div>Accuracy: <span id="accuracy">--</span>m</div>
  </div>

  <div id="distance-display" style="display:none;">
    <div id="treasure-distance">Searching for treasure...</div>
  </div>

  <script type="module" src="src/main.js"></script>
</body>
</html>
```

#### src/main.js

```javascript
import * as THREE from 'three';
import * as LocAR from 'locar';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

// =============================================================
// Configuration: Set your treasure GPS coordinates here
// =============================================================
const TREASURES = [
  {
    id: 'treasure-1',
    name: 'Golden Chest',
    lat: 37.5665,     // Example: Seoul City Hall latitude
    lon: 126.9780,    // Example: Seoul City Hall longitude
    modelUrl: '/models/treasure-chest.glb',
    scale: 2,
    captureRadius: 15  // meters -- user must be within this distance to "collect"
  },
  // Add more treasures here...
];

// =============================================================
// Scene Setup
// =============================================================
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.001,
  1000
);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap at 2x for performance
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Responsive resize
window.addEventListener('resize', () => {
  renderer.setSize(window.innerWidth, window.innerHeight);
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
});

// Lighting for 3D models
const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
scene.add(ambientLight);
const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
directionalLight.position.set(0, 10, 5);
scene.add(directionalLight);

// =============================================================
// LocAR.js Initialization
// =============================================================
const locar = new LocAR.LocationBased(scene, camera);
const deviceOrientationControls = new LocAR.DeviceOrientationControls(camera);

// Webcam (camera feed as scene background)
const webcam = new LocAR.Webcam({
  video: {
    facingMode: 'environment',
    width: { ideal: 1280 },
    height: { ideal: 720 }
  }
});

// =============================================================
// UI Elements
// =============================================================
const startButton = document.getElementById('start-button');
const statusDiv = document.getElementById('status');
const gpsStatus = document.getElementById('gps-status');
const orientationStatus = document.getElementById('orientation-status');
const cameraStatus = document.getElementById('camera-status');
const accuracySpan = document.getElementById('accuracy');
const distanceDisplay = document.getElementById('distance-display');
const treasureDistance = document.getElementById('treasure-distance');

// =============================================================
// State
// =============================================================
let userLat = null;
let userLon = null;
let firstGps = true;
const gltfLoader = new GLTFLoader();
const treasureModels = new Map(); // id -> THREE.Object3D
const animationMixers = [];       // for animated models
const clock = new THREE.Clock();

// =============================================================
// Start Button Handler (REQUIRED: user gesture for iOS permissions)
// =============================================================
startButton.addEventListener('click', async () => {
  startButton.style.display = 'none';
  statusDiv.style.display = 'block';
  distanceDisplay.style.display = 'block';

  // --- Step 1: Camera ---
  webcam.on('webcamstarted', (ev) => {
    scene.background = ev.texture;
    cameraStatus.textContent = 'Active';
    cameraStatus.style.color = '#0f0';
  });

  webcam.on('webcamerror', (error) => {
    cameraStatus.textContent = `Error: ${error.message || error.code}`;
    cameraStatus.style.color = '#f00';
    console.error('Webcam error:', error);
  });

  // --- Step 2: Device Orientation (compass) ---
  // LocAR.js handles iOS requestPermission internally via
  // DeviceOrientationControls, but we still need the user gesture
  // (this click handler) to be the trigger.
  deviceOrientationControls.on('deviceorientationgranted', (ev) => {
    ev.target.connect();
    orientationStatus.textContent = 'Active';
    orientationStatus.style.color = '#0f0';
  });

  deviceOrientationControls.on('deviceorientationerror', (error) => {
    orientationStatus.textContent = `Error: ${error.code}`;
    orientationStatus.style.color = '#f00';
    console.error('Orientation error:', error);

    // Fallback: still usable without compass, just no rotation tracking
    // User will see objects but they won't be directionally accurate
  });

  // Initialize device orientation (triggers iOS permission dialog)
  deviceOrientationControls.init();

  // --- Step 3: GPS ---
  locar.on('gpsupdate', (pos, distMoved) => {
    userLat = pos.coords.latitude;
    userLon = pos.coords.longitude;
    accuracySpan.textContent = pos.coords.accuracy.toFixed(1);
    gpsStatus.textContent = `${userLat.toFixed(5)}, ${userLon.toFixed(5)}`;
    gpsStatus.style.color = '#0f0';

    if (firstGps) {
      firstGps = false;
      // Place treasures once we know our position
      placeTreasures();
    }

    // Update distance displays
    updateTreasureDistances();
  });

  locar.on('gpserror', (error) => {
    gpsStatus.textContent = `Error: ${error.code} - ${error.message}`;
    gpsStatus.style.color = '#f00';
    console.error('GPS error:', error);
  });

  // Start GPS tracking
  locar.startGps();

  // --- Step 4: Start render loop ---
  renderer.setAnimationLoop(animate);
});

// =============================================================
// Place Treasure Models at GPS Coordinates
// =============================================================
function placeTreasures() {
  for (const treasure of TREASURES) {
    // Option A: Load 3D GLB model
    gltfLoader.load(
      treasure.modelUrl,
      (gltf) => {
        const model = gltf.scene;
        model.scale.set(treasure.scale, treasure.scale, treasure.scale);

        // Handle animations if present
        if (gltf.animations && gltf.animations.length > 0) {
          const mixer = new THREE.AnimationMixer(model);
          gltf.animations.forEach((clip) => {
            mixer.clipAction(clip).play();
          });
          animationMixers.push(mixer);
        }

        // Place model at GPS coordinates using LocAR
        locar.add(model, treasure.lon, treasure.lat);

        // Adjust vertical position (so it's not at ground level)
        model.position.y = -1.0; // Slightly below eye level

        treasureModels.set(treasure.id, model);
        console.log(`Treasure "${treasure.name}" placed at ${treasure.lat}, ${treasure.lon}`);
      },
      (progress) => {
        // Loading progress
        const pct = (progress.loaded / progress.total * 100).toFixed(0);
        console.log(`Loading ${treasure.name}: ${pct}%`);
      },
      (error) => {
        console.error(`Failed to load ${treasure.name}:`, error);
        // Fallback: use a simple colored box as treasure marker
        placeFallbackTreasure(treasure);
      }
    );
  }
}

// Fallback: simple box if GLB fails to load
function placeFallbackTreasure(treasure) {
  const geometry = new THREE.BoxGeometry(2, 2, 2);
  const material = new THREE.MeshLambertMaterial({ color: 0xFFD700 }); // Gold
  const cube = new THREE.Mesh(geometry, material);
  locar.add(cube, treasure.lon, treasure.lat);
  cube.position.y = -1.0;
  treasureModels.set(treasure.id, cube);
}

// =============================================================
// Distance Calculation (Haversine formula)
// =============================================================
function haversineDistance(lat1, lon1, lat2, lon2) {
  const R = 6371e3; // Earth radius in meters
  const phi1 = lat1 * Math.PI / 180;
  const phi2 = lat2 * Math.PI / 180;
  const deltaPhi = (lat2 - lat1) * Math.PI / 180;
  const deltaLambda = (lon2 - lon1) * Math.PI / 180;

  const a = Math.sin(deltaPhi / 2) ** 2 +
            Math.cos(phi1) * Math.cos(phi2) *
            Math.sin(deltaLambda / 2) ** 2;
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));

  return R * c; // distance in meters
}

function updateTreasureDistances() {
  if (userLat === null || userLon === null) return;

  let nearest = null;
  let nearestDist = Infinity;

  for (const treasure of TREASURES) {
    const dist = haversineDistance(userLat, userLon, treasure.lat, treasure.lon);
    if (dist < nearestDist) {
      nearestDist = dist;
      nearest = treasure;
    }

    // Check if within capture radius
    if (dist <= treasure.captureRadius) {
      onTreasureFound(treasure, dist);
    }
  }

  if (nearest) {
    if (nearestDist < 1000) {
      treasureDistance.textContent =
        `${nearest.name}: ${nearestDist.toFixed(0)}m away`;
    } else {
      treasureDistance.textContent =
        `${nearest.name}: ${(nearestDist / 1000).toFixed(1)}km away`;
    }
  }
}

function onTreasureFound(treasure, distance) {
  treasureDistance.textContent =
    `Found ${treasure.name}! (${distance.toFixed(0)}m)`;
  treasureDistance.style.background = 'rgba(76, 175, 80, 0.9)';

  // Add visual feedback -- make model spin faster or glow
  const model = treasureModels.get(treasure.id);
  if (model) {
    // Example: scale up as "collected" animation
    model.scale.multiplyScalar(1.5);
  }

  // Here you would trigger game logic: save to localStorage, show popup, etc.
  console.log(`TREASURE FOUND: ${treasure.name} at distance ${distance.toFixed(1)}m`);
}

// =============================================================
// Animation Loop
// =============================================================
function animate() {
  const delta = clock.getDelta();

  // Update device orientation (compass tracking)
  deviceOrientationControls.update();

  // Update 3D model animations
  for (const mixer of animationMixers) {
    mixer.update(delta);
  }

  // Optional: add idle rotation to treasure models
  for (const [id, model] of treasureModels) {
    model.rotation.y += 0.01; // Slow spin
  }

  // Render scene
  renderer.render(scene, camera);
}
```

### 6.2 Testing Without Physical Movement

For development/testing, replace `locar.startGps()` with fake GPS coordinates:

```javascript
// Instead of: locar.startGps();
// Use fake position for desktop/testing:
locar.fakeGps(126.9780, 37.5665);  // Note: (longitude, latitude) order!

// Place treasure slightly north of fake position
locar.add(cube, 126.9780, 37.5670);
```

### 6.3 iOS-Specific Permission Handler (Standalone)

If you need more granular control over iOS permissions than LocAR provides:

```javascript
/**
 * Request all required permissions for AR on iOS Safari.
 * MUST be called from a user gesture (click/tap handler).
 */
async function requestIOSPermissions() {
  const results = {
    camera: false,
    orientation: false,
    geolocation: false
  };

  // 1. Camera
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment' }
    });
    results.camera = true;
    // Don't forget to stop tracks if you're just testing permission
    // stream.getTracks().forEach(t => t.stop());
  } catch (err) {
    console.warn('Camera permission denied:', err);
  }

  // 2. Device Orientation (iOS 13+ only)
  if (typeof DeviceOrientationEvent !== 'undefined' &&
      typeof DeviceOrientationEvent.requestPermission === 'function') {
    try {
      const permission = await DeviceOrientationEvent.requestPermission();
      results.orientation = (permission === 'granted');
    } catch (err) {
      console.warn('Orientation permission denied:', err);
    }
  } else {
    // Android or older iOS -- no permission needed
    results.orientation = true;
  }

  // 3. Geolocation
  try {
    await new Promise((resolve, reject) => {
      navigator.geolocation.getCurrentPosition(resolve, reject, {
        enableHighAccuracy: true,
        timeout: 10000
      });
    });
    results.geolocation = true;
  } catch (err) {
    console.warn('Geolocation permission denied:', err);
  }

  return results;
}
```

---

## 7. Risk Assessment & Mitigations

### 7.1 Risk Matrix

| Risk | Severity | Probability | Mitigation |
|------|----------|-------------|------------|
| iOS Safari repeated camera prompts in PWA mode | High | High | Use `display: "browser"` in manifest; do NOT use standalone mode |
| GPS inaccuracy in urban/indoor environments | Medium | High | Use 15m capture radius; show distance indicator; allow manual "I'm here" button |
| Compass calibration errors (sensor drift) | Medium | Medium | LocAR.js smoothingFactor; prompt user to calibrate (figure-8 motion); show calibration quality indicator |
| 3D model loading failures (network) | Low | Medium | Fallback to colored box geometry; pre-cache models with Service Worker |
| Battery drain from continuous camera + GPS | Medium | High | Pause when backgrounded; reduce GPS frequency when stationary; show battery warning |
| WebGL context lost (low memory) | Medium | Low | Handle `webglcontextlost` event; re-initialize renderer; reduce texture sizes |
| iOS 14 or earlier (no WebGL2) | Low | Low | Show "device not supported" message with minimum requirements |
| DeviceOrientation denied by user | Medium | Low | Fallback to map-only mode without AR camera overlay |

### 7.2 Browser Feature Detection

```javascript
function checkARCapability() {
  const capabilities = {
    webgl2: !!document.createElement('canvas').getContext('webgl2'),
    getUserMedia: !!(navigator.mediaDevices && navigator.mediaDevices.getUserMedia),
    geolocation: !!navigator.geolocation,
    deviceOrientation: !!window.DeviceOrientationEvent,
    isSecureContext: window.isSecureContext,  // HTTPS required
    isIOS: /iPad|iPhone|iPod/.test(navigator.userAgent),
    isAndroid: /Android/.test(navigator.userAgent)
  };

  capabilities.canRunAR =
    capabilities.webgl2 &&
    capabilities.getUserMedia &&
    capabilities.geolocation &&
    capabilities.deviceOrientation &&
    capabilities.isSecureContext;

  return capabilities;
}
```

---

## 8. Sources

### Official Documentation & Repositories
- [LocAR.js GitHub Repository](https://github.com/AR-js-org/locar.js) -- v0.1.8, MIT License
- [LocAR.js npm](https://www.npmjs.com/package/locar) -- Installation and version info
- [AR.js Documentation](https://ar-js-org.github.io/AR.js-Docs/) -- Location-based AR docs
- [AR.js GitHub Repository](https://github.com/AR-js-org/AR.js) -- v3.4.8, 5.9k stars
- [MindAR.js GitHub Repository](https://github.com/hiukim/mind-ar-js) -- v latest, 2.7k stars
- [Three.js](https://threejs.org/) -- r175, MIT License
- [Three.js GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
- [A-Frame](https://aframe.io/) -- v1.7.1
- [model-viewer](https://modelviewer.dev/) -- Google's 3D web component
- [glTF Specification (Khronos)](https://www.khronos.org/gltf/)

### Browser Compatibility
- [Can I Use - WebXR Device API](https://caniuse.com/webxr) -- iOS Safari: 0% support
- [Can I Use - WebGL 2.0](https://caniuse.com/webgl2) -- iOS Safari 15+: supported
- [MDN - GeolocationCoordinates.accuracy](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy)
- [MDN - MediaDevices.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

### iOS-Specific Issues
- [LocAR.js Issue #7 - iOS not working](https://github.com/AR-js-org/locar.js/issues/7) -- Fixed in v0.1.0
- [LocAR.js Issue #18 - Model drift on rotation](https://github.com/AR-js-org/locar.js/issues/18) -- smoothingFactor fix
- [WebKit Bug #215884 - getUserMedia recurring permission prompts in standalone](https://bugs.webkit.org/show_bug.cgi?id=215884) -- Still open
- [Apple Developer Forums - WebXR AR module](https://developer.apple.com/forums/thread/756850) -- Not supported
- [iOS PWA Camera Access Issues (STRICH KB)](https://kb.strich.io/article/29-camera-access-issues-in-ios-pwa)
- [DeviceOrientationEvent.requestPermission() on iOS 13+](https://dev.to/li/how-to-requestpermission-for-devicemotion-and-deviceorientation-events-in-ios-13-46g2)

### 8th Wall Transition
- [8th Wall Open Source Transition](https://www.8thwall.com/blog/post/208587408737/8th-wall-open-source) -- Feb 2026 shutdown
- [8th Wall Migration FAQ](https://www.8thwall.com/docs/migration/faq/) -- Hosted projects locked
- [8th Wall Engine Distribution](https://www.8thwall.com/blog/post/202888018234/8th-wall-update-engine-distribution-and-open-source-plans) -- Binary license

### Performance & Optimization
- [Three.js 100 Performance Tips (2026)](https://www.utsubo.com/blog/threejs-best-practices-100-tips)
- [Optimizing 3D Models for Mobile and Web](https://www.iplocation.net/optimizing-3d-models-for-mobile-and-web-applications)
- [Edge-Assisted Energy Optimization for Mobile AR (Scientific Reports)](https://www.nature.com/articles/s41598-025-93731-w)
- [Web AR Challenges (Rock Paper Reality)](https://rockpaperreality.com/insights/web-ar/web-ar-challenges/)

### Commercial Alternatives
- [Zappar Supported Devices](https://docs.zap.works/general/platform/supported-devices/)
- [Niantic Lightship VPS for Web](https://nianticlabs.com/news/lightship-vps-web?hl=en)

---

## Appendix A: Quick Decision Flowchart

```
User Device Check
       |
       v
  Has WebGL2? ──No──> Show "Unsupported Device" message
       |
      Yes
       |
       v
  Has Camera + GPS + Orientation? ──No──> Map-only fallback mode
       |
      Yes
       |
       v
  Is iOS? ──Yes──> Show "Tap to Start" button (user gesture required)
       |              └──> Request DeviceOrientation + Camera + GPS permissions
      No (Android)
       |
       v
  Auto-start AR experience (no permission dialog needed for orientation)
       |
       v
  Load LocAR.js + Three.js + GLB models
       |
       v
  GPS tracking + Camera overlay + 3D treasures at coordinates
```

## Appendix B: Version Pinning Recommendation

For production stability, pin these exact versions:

```json
{
  "dependencies": {
    "locar": "0.1.8",
    "three": "0.175.0"
  },
  "devDependencies": {
    "vite": "5.4.14"
  }
}
```

These versions are confirmed compatible as of March 2026. LocAR.js 0.1.8 was specifically tested with Three.js 0.175.0.
