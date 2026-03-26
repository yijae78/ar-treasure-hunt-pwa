# Location Technology & Safety Systems Research Report

> **AR Treasure Hunt PWA — Step 2 Research Deliverable**
> **Date**: 2026-03-26
> **Researcher**: @ar-researcher
> **Consumers**: Step 5 (System Architecture Design), Step 6-8 (Implementation)

---

## Table of Contents

1. [GPS Accuracy & Filtering](#1-gps-accuracy--filtering)
2. [QR Code Indoor Position Calibration](#2-qr-code-indoor-position-calibration)
3. [Geofencing System](#3-geofencing-system)
4. [Safety Warning System](#4-safety-warning-system)
5. [Korean Privacy Law for Children's Location Data](#5-korean-privacy-law-for-childrens-location-data)
6. [Supabase Free Tier Constraints](#6-supabase-free-tier-constraints)
7. [Offline-First Architecture](#7-offline-first-architecture)

---

## 1. GPS Accuracy & Filtering

### 1.1 Accuracy by Environment

The Web Geolocation API exposes accuracy via `GeolocationCoordinates.accuracy` — a 95%-confidence radius in meters ([MDN Reference](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy)).

| Environment | Typical Accuracy | Source | Notes |
|---|---|---|---|
| Outdoor, clear sky | 3-5 m | GPS (GNSS) | Requires 4+ satellite lock; warm-up time ~5-15 s |
| Outdoor, urban canyon | 5-10 m | GPS + Wi-Fi | Building reflections degrade signal |
| Indoor, near windows | 8-15 m | Wi-Fi + cell tower | GPS signal attenuated but partially receivable |
| Indoor, deep interior | 15-50+ m | Cell tower + IP | GPS essentially unavailable; Wi-Fi AP density matters |
| Basement (B1) | 20-100+ m | Cell tower only | Extremely unreliable; QR calibration essential |

**Key finding for church building (B1-5F)**: Indoor GPS will consistently return accuracy values >10 m. For floors B1-2F, accuracy will frequently exceed 20 m. This makes QR-code-based position calibration **mandatory** for indoor AR treasure placement.

### 1.2 watchPosition vs getCurrentPosition

`getCurrentPosition()` often returns a cached, low-accuracy position even with `enableHighAccuracy: true`. Use `watchPosition()` instead — it allows the GPS module to "warm up" over several readings, progressively improving accuracy ([DEV Community Reference](https://dev.to/3dayweek/how-to-get-an-accurate-position-estimate-from-the-geolocation-api-in-javascript-1njf)).

```javascript
// RECOMMENDED: watchPosition with accuracy filtering
const watchId = navigator.geolocation.watchPosition(
  (position) => {
    const { latitude, longitude, accuracy } = position.coords;

    // Discard low-accuracy readings
    if (accuracy > 20) {
      console.warn(`GPS accuracy too low: ${accuracy}m, discarding`);
      return;
    }

    // Apply to game state
    updatePlayerPosition({ latitude, longitude, accuracy });
  },
  (error) => {
    handleGeolocationError(error);
  },
  {
    enableHighAccuracy: true,  // Use GPS hardware (higher battery cost)
    maximumAge: 2000,          // Accept cached position up to 2s old
    timeout: 10000             // Fail after 10s if no position
  }
);

// CRITICAL: Always clean up when done
function stopTracking() {
  navigator.geolocation.clearWatch(watchId);
}
```

### 1.3 GPS Jitter Filtering Techniques

#### 1.3.1 Accuracy Threshold Filtering (Simplest, Implement First)

```javascript
const ACCURACY_THRESHOLDS = {
  OUTDOOR_HIGH: 5,     // Outdoor precise (for treasure proximity)
  OUTDOOR_NORMAL: 10,  // Outdoor navigation
  INDOOR_NORMAL: 20,   // Indoor with QR calibration
  DISCARD: 30          // Too inaccurate, discard entirely
};

function filterByAccuracy(position, mode = 'OUTDOOR_NORMAL') {
  const threshold = ACCURACY_THRESHOLDS[mode];
  if (position.coords.accuracy > threshold) {
    return null; // Discard
  }
  return position;
}
```

#### 1.3.2 Kalman Filter (Best for Continuous Tracking)

A Kalman filter reduces GPS error from ~9.4 m to ~3.6 m in clear conditions ([Research Paper](https://arxiv.org/pdf/1803.08325)). Apply independently to latitude and longitude.

**Library**: [kalmanjs](https://github.com/wouterbulten/kalmanjs) — no dependencies, small footprint.

```javascript
import KalmanFilter from 'kalmanjs';

// Separate filter for each dimension
const latFilter = new KalmanFilter({ R: 0.01, Q: 3 });
const lngFilter = new KalmanFilter({ R: 0.01, Q: 3 });

// R = measurement noise (lower = trust measurements more)
// Q = process noise (higher = allow faster changes)

function filterGPSKalman(lat, lng) {
  return {
    latitude: latFilter.filter(lat),
    longitude: lngFilter.filter(lng)
  };
}
```

**Parameter tuning guide**:
- Walking speed: `R: 0.01, Q: 3` (responsive to movement)
- Standing still (reading AR): `R: 0.001, Q: 0.5` (heavy smoothing)

#### 1.3.3 Exponential Moving Average (Simple, Good for AR)

AR.js uses this internally with formula: `smoothed = k * newValue + (1 - k) * previousSmoothed` ([AR.js Docs](https://ar-js-org.github.io/AR.js-Docs/location-based/)).

```javascript
class GPSExponentialSmoothing {
  constructor(smoothingFactor = 0.3) {
    this.k = smoothingFactor; // 0.1 = heavy smoothing, 0.5 = responsive
    this.lat = null;
    this.lng = null;
  }

  update(lat, lng) {
    if (this.lat === null) {
      this.lat = lat;
      this.lng = lng;
    } else {
      this.lat = this.k * lat + (1 - this.k) * this.lat;
      this.lng = this.k * lng + (1 - this.k) * this.lng;
    }
    return { latitude: this.lat, longitude: this.lng };
  }
}
```

#### 1.3.4 Speed-Based Outlier Rejection

```javascript
function isPhysicallyPossible(prevPos, newPos, timeDeltaMs) {
  const distance = haversineDistance(prevPos, newPos); // meters
  const speed = distance / (timeDeltaMs / 1000);      // m/s
  const MAX_WALKING_SPEED = 3; // m/s (~10.8 km/h, fast walk)
  return speed <= MAX_WALKING_SPEED;
}
```

### 1.4 Battery Optimization Strategy

```mermaid
stateDiagram-v2
    [*] --> ActiveTracking: Game Started
    ActiveTracking --> ReducedTracking: AR Scene Open (stationary)
    ReducedTracking --> ActiveTracking: AR Scene Closed
    ActiveTracking --> Paused: App Backgrounded
    Paused --> ActiveTracking: App Foregrounded
    ActiveTracking --> [*]: Game Ended

    state ActiveTracking {
        note: enableHighAccuracy=true\nmaximumAge=2000\nSmoothing=EMA(0.3)
    }
    state ReducedTracking {
        note: enableHighAccuracy=false\nmaximumAge=10000\nSmoothing=Kalman(heavy)
    }
    state Paused {
        note: clearWatch()\nNo GPS polling
    }
```

**Recommended tiered approach**:

| Mode | enableHighAccuracy | maximumAge | Polling Rate | Use Case |
|---|---|---|---|---|
| Active Navigation | `true` | 2000 ms | ~1/sec | Walking between treasures |
| AR Viewing | `false` | 10000 ms | ~0.1/sec | Stationary, viewing AR content |
| Background | `clearWatch()` | N/A | None | App not in foreground |

**iOS-specific**: iOS Safari throttles GPS polling when the page is not visible. `visibilitychange` event must trigger `clearWatch()` and re-register on resume.

**Android-specific**: Chrome on Android continues GPS in background briefly but battery saver mode can kill it. Use `Page Visibility API` to detect and handle.

### 1.5 Recommendation for This Project

Use a **3-layer filtering pipeline**:

```
Raw GPS → Accuracy Threshold (>20m discard) → Speed Outlier Rejection → EMA Smoothing (k=0.3)
```

Kalman filter is more sophisticated but EMA is sufficient for a walking-pace children's game and matches what AR.js already uses internally.

---

## 2. QR Code Indoor Position Calibration

### 2.1 Position Data Format in QR Codes

Encode position as compact JSON. Each QR code represents a known physical location in the church building.

```json
{
  "v": 1,
  "id": "qr-3f-hallway-01",
  "f": 3,
  "x": 37.5665,
  "y": 126.9780,
  "alt": 12.5,
  "lx": 45.2,
  "ly": 30.8,
  "ts": "2026-03-01"
}
```

| Field | Type | Description |
|---|---|---|
| `v` | int | Schema version (for future-proofing) |
| `id` | string | Unique marker ID |
| `f` | int | Floor number (-1=B1, 1=1F, ..., 5=5F) |
| `x` | float | Latitude (WGS84) |
| `y` | float | Longitude (WGS84) |
| `alt` | float | Altitude in meters (optional, for AR z-axis) |
| `lx` | float | Local X in meters from building reference point |
| `ly` | float | Local Y in meters from building reference point |
| `ts` | string | Marker placement date (admin reference) |

**Total JSON size**: ~120-150 bytes — well within QR code capacity (up to 4,296 alphanumeric characters for Version 40).

### 2.2 QR Scan → Position Calibration Workflow

```mermaid
sequenceDiagram
    participant User
    participant Camera as Camera Feed
    participant QR as QR Scanner
    participant Pos as Position Engine
    participant AR as AR Scene

    User->>Camera: Points phone at QR marker
    Camera->>QR: Video frame
    QR->>QR: Decode QR content
    QR->>Pos: {id, floor, x, y, lx, ly}
    Pos->>Pos: Calculate GPS offset<br/>(QR position - current GPS)
    Pos->>Pos: Store calibration:<br/>offset, timestamp, confidence=HIGH
    Pos->>AR: Re-anchor scene at calibrated position
    AR->>User: AR content snaps to correct location

    Note over Pos: Over time, GPS drift accumulates
    Pos->>Pos: Detect drift > threshold (5m)
    Pos->>User: "Scan nearby QR code to recalibrate"
```

**Offset calculation**:

```javascript
function calibrateFromQR(qrData, currentGPS) {
  const offset = {
    latOffset: qrData.x - currentGPS.latitude,
    lngOffset: qrData.y - currentGPS.longitude,
    floor: qrData.f,
    localX: qrData.lx,
    localY: qrData.ly,
    timestamp: Date.now(),
    confidence: 1.0  // Maximum confidence at scan time
  };

  // Store calibration
  positionState.calibration = offset;
  positionState.mode = 'CALIBRATED';

  return {
    latitude: qrData.x,
    longitude: qrData.y,
    floor: qrData.f,
    source: 'QR_CALIBRATED'
  };
}

function applyCalibratedPosition(rawGPS) {
  if (!positionState.calibration) return rawGPS;

  const cal = positionState.calibration;
  const age = Date.now() - cal.timestamp;

  // Decay confidence over time (GPS drift accumulates)
  const decayFactor = Math.max(0, 1 - (age / 300000)); // 5 min full decay

  return {
    latitude: rawGPS.latitude + (cal.latOffset * decayFactor),
    longitude: rawGPS.longitude + (cal.lngOffset * decayFactor),
    floor: cal.floor,
    confidence: decayFactor,
    source: decayFactor > 0.3 ? 'QR_CALIBRATED' : 'GPS_DRIFTED'
  };
}
```

### 2.3 QR Code Scanning Libraries (Browser-Compatible)

| Library | Size | WebWorker | Native BarcodeDetector | Active | Best For |
|---|---|---|---|---|---|
| [qr-scanner](https://github.com/nimiq/qr-scanner) (Nimiq) | 59 kB (16 kB gz), 15 kB with native | Yes | Yes | Yes | **Recommended** — best performance, 2-3x higher detection rate |
| [html5-qrcode](https://github.com/mebjas/html5-qrcode) | ~120 kB | No | Yes | Yes | Easy UI, good for standalone scanning |
| [jsQR](https://github.com/nickstenning/jsqr) | ~55 kB | No | No | **Dormant** | Legacy projects only |
| [@zxing/browser](https://github.com/zxing-js/browser) | ~180 kB | No | No | Yes | Multi-format barcode support |

**Recommendation**: Use **qr-scanner** (Nimiq). It runs in a WebWorker (keeps UI responsive during AR rendering), has the highest detection rate, and automatically uses native `BarcodeDetector` when available (Chrome 83+, Edge 83+).

### 2.4 Camera Sharing: QR Scanner + AR Camera

**Critical challenge**: Both the QR scanner and the AR framework (A-Frame/AR.js) need camera access. They cannot simultaneously control the same `<video>` element.

**Solution: Time-multiplexed approach**

```mermaid
stateDiagram-v2
    [*] --> AR_MODE: Default
    AR_MODE --> SCAN_MODE: User taps "Scan QR"
    SCAN_MODE --> CALIBRATING: QR Decoded
    CALIBRATING --> AR_MODE: Position Updated
    SCAN_MODE --> AR_MODE: Cancel / Timeout (10s)

    state AR_MODE {
        note: AR.js controls camera\nQR scanner inactive
    }
    state SCAN_MODE {
        note: AR paused\nqr-scanner controls camera
    }
```

```javascript
// Approach: Pause AR, scan QR, resume AR
async function enterQRScanMode() {
  // 1. Pause AR rendering (don't release camera yet)
  arScene.pause();

  // 2. Get the existing video stream from AR
  const videoEl = document.querySelector('#arjs-video');

  // 3. Initialize QR scanner on same video element
  const qrScanner = new QrScanner(
    videoEl,
    (result) => {
      const qrData = JSON.parse(result.data);
      calibrateFromQR(qrData, currentGPS);
      exitQRScanMode(qrScanner);
    },
    {
      returnDetailedScanResult: true,
      highlightScanRegion: true
    }
  );

  await qrScanner.start();
  showOverlay('Point camera at a QR marker');
}

function exitQRScanMode(qrScanner) {
  qrScanner.stop();
  qrScanner.destroy();
  arScene.play(); // Resume AR rendering
  hideOverlay();
}
```

**Alternative (frame-tapping)**: Use `qr-scanner`'s static method to scan individual frames captured from the AR video, avoiding camera conflict entirely:

```javascript
// Scan a single frame from AR camera periodically
setInterval(async () => {
  const videoEl = document.querySelector('#arjs-video');
  try {
    const result = await QrScanner.scanImage(videoEl);
    const qrData = JSON.parse(result);
    calibrateFromQR(qrData, currentGPS);
  } catch (e) {
    // No QR code in frame — this is normal
  }
}, 2000); // Check every 2 seconds
```

### 2.5 Position State Machine

```mermaid
stateDiagram-v2
    [*] --> GPS_ONLY: App Start
    GPS_ONLY --> QR_SCANNED: QR Code Detected
    QR_SCANNED --> CALIBRATED: Offset Calculated
    CALIBRATED --> GPS_DRIFT_DETECTED: drift > 5m OR age > 3min
    GPS_DRIFT_DETECTED --> RE_SCAN_NEEDED: confidence < 0.3
    RE_SCAN_NEEDED --> QR_SCANNED: New QR Scanned
    RE_SCAN_NEEDED --> GPS_ONLY: User dismisses / outdoor
    CALIBRATED --> GPS_ONLY: Floor changed (elevator/stairs)
    GPS_DRIFT_DETECTED --> CALIBRATED: drift corrected (< 3m)
```

```typescript
type PositionMode =
  | 'GPS_ONLY'           // No calibration, outdoor or initial state
  | 'QR_SCANNED'         // QR detected, processing
  | 'CALIBRATED'         // Position calibrated, high confidence
  | 'GPS_DRIFT_DETECTED' // Drift detected, degrading confidence
  | 'RE_SCAN_NEEDED';    // Must re-scan for reliable indoor position

interface PositionState {
  mode: PositionMode;
  gps: { lat: number; lng: number; accuracy: number };
  calibration: {
    offset: { lat: number; lng: number };
    floor: number;
    timestamp: number;
    confidence: number; // 0.0 - 1.0
  } | null;
  lastQRScan: {
    markerId: string;
    timestamp: number;
  } | null;
}
```

### 2.6 QR Marker Placement Strategy for Church (B1-5F)

```
Floor  | Markers | Placement Strategy
-------|---------|----------------------------------------------------
B1     | 4-6     | Every stairwell exit, elevator lobby, fellowship hall entrance
1F     | 6-8     | Main entrance (x2), lobby corners, hallway intersections,
       |         | education wing entrance, chapel entrance
2F     | 4-6     | Stairwell exits, classroom corridor junctions,
       |         | multipurpose room entrance
3F     | 4-6     | Same pattern as 2F
4F     | 3-4     | Stairwell exits, main corridor
5F     | 3-4     | Stairwell exits, rooftop access area
Outdoor| 0       | GPS is sufficient; no QR needed
-------|---------|----------------------------------------------------
TOTAL  | 24-34   | ~5 markers per floor average
```

**Placement rules**:
1. **Every floor transition point** (stairwell, elevator) gets a marker — floor detection is the hardest GPS problem
2. **Every corridor intersection** — navigation decision points
3. **Every treasure location** within 3 m — ensures AR placement accuracy where it matters most
4. **Eye-level height** (1.2-1.4 m for children) on walls, with clear 30 cm margin around QR
5. **Minimum 10 cm x 10 cm** QR code size for reliable scanning at 50 cm distance
6. **Laminated and secured** — VBS event environment with active children

**Print specification**: QR Version 6 (41x41 modules) is sufficient for the JSON payload. At 10 cm size, each module is ~2.4 mm — well above the minimum readable size.

---

## 3. Geofencing System

### 3.1 Web Geolocation API + Point-in-Polygon

The geofencing system uses `watchPosition()` to continuously track the player's location and `@turf/boolean-point-in-polygon` to check if they remain within defined safe zones.

```javascript
import booleanPointInPolygon from '@turf/boolean-point-in-polygon';
import { point, polygon } from '@turf/helpers';
import buffer from '@turf/buffer';

// Safe zone polygon (defined by admin via Leaflet)
const safeZone = polygon([[
  [126.9770, 37.5660],
  [126.9790, 37.5660],
  [126.9790, 37.5675],
  [126.9770, 37.5675],
  [126.9770, 37.5660]  // Close the polygon
]]);

// Warning zone = safe zone shrunk by 5 meters inward
// (Or: buffer the boundary outward and check the "approaching" ring)
const warningBuffer = buffer(safeZone, -5, { units: 'meters' });

function checkGeofence(lat, lng) {
  const playerPoint = point([lng, lat]); // GeoJSON is [lng, lat]!

  const inSafeZone = booleanPointInPolygon(playerPoint, safeZone);
  const inWarningZone = !booleanPointInPolygon(playerPoint, warningBuffer)
                        && inSafeZone;

  if (!inSafeZone) {
    return { status: 'OUTSIDE', action: 'BLOCK_AR' };
  } else if (inWarningZone) {
    return { status: 'WARNING', action: 'SHOW_BOUNDARY_ALERT' };
  } else {
    return { status: 'SAFE', action: 'NONE' };
  }
}
```

### 3.2 Admin Interface: Drawing Safe Zones with Leaflet

Use [Leaflet.draw](https://leaflet.github.io/Leaflet.draw/docs/leaflet-draw-latest.html) for the admin panel where leaders define play areas.

```javascript
import L from 'leaflet';
import 'leaflet-draw';

const map = L.map('admin-map').setView([37.5665, 126.9780], 18);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);

const drawnItems = new L.FeatureGroup();
map.addLayer(drawnItems);

const drawControl = new L.Control.Draw({
  draw: {
    polygon: {
      allowIntersection: false,
      shapeOptions: { color: '#00ff00', weight: 3 }
    },
    rectangle: true,
    circle: false,      // Circles don't map well to point-in-polygon
    polyline: false,
    marker: false,
    circlemarker: false
  },
  edit: {
    featureGroup: drawnItems,
    remove: true
  }
});
map.addControl(drawControl);

// Capture polygon coordinates when admin finishes drawing
map.on(L.Draw.Event.CREATED, (event) => {
  const layer = event.layer;
  drawnItems.addLayer(layer);

  // Extract GeoJSON for storage in Supabase
  const geoJSON = layer.toGeoJSON();
  saveGeofenceToSupabase(geoJSON);
});

async function saveGeofenceToSupabase(geoJSON) {
  await supabase
    .from('geofences')
    .upsert({
      id: 'main-play-zone',
      name: 'Church Campus Play Area',
      geojson: geoJSON,
      floor: null,  // null = all floors
      updated_at: new Date().toISOString()
    });
}
```

### 3.3 Alert Trigger Zones

```mermaid
graph TB
    subgraph Zones
        CORE[Core Play Zone<br/>Normal gameplay]
        WARNING[Warning Ring<br/>5m buffer inside boundary]
        OUTSIDE[Outside Boundary<br/>AR blocked]
    end

    CORE --> |Approaching edge| WARNING
    WARNING --> |Returns to center| CORE
    WARNING --> |Crosses boundary| OUTSIDE
    OUTSIDE --> |Returns inside| WARNING
```

| Zone | Trigger | Player Action | System Action |
|---|---|---|---|
| Core Zone | Inside safe polygon, >5m from edge | Normal gameplay | None |
| Warning Ring | Inside polygon, <5m from edge | Vibration + overlay | "You're near the boundary! Turn back." |
| Outside | Outside polygon | Forced pause | AR hidden, map shows return path, alert sound |

### 3.4 Performance Considerations

**Turf.js `booleanPointInPolygon`** uses the ray-casting algorithm with O(n) complexity where n = number of polygon edges. For a typical church campus polygon (10-30 vertices), this executes in <0.1 ms.

```javascript
// Performance is not a concern: checking ~30 vertices on every GPS update (~1/sec)
// is trivial compared to AR rendering (16ms/frame budget at 60fps)

// Optimization: only check when position actually changes
let lastCheckedPosition = null;

function onPositionUpdate(lat, lng) {
  // Skip if position hasn't moved significantly (within 1m)
  if (lastCheckedPosition &&
      haversineDistance(lastCheckedPosition, {lat, lng}) < 1) {
    return;
  }

  lastCheckedPosition = { lat, lng };
  const result = checkGeofence(lat, lng);
  handleGeofenceResult(result);
}
```

**Multiple geofences**: If defining per-floor zones, use a spatial index or simply filter by current floor first. With <10 zones total, brute-force iteration is fine.

### 3.5 Supabase Schema for Geofences

```sql
CREATE TABLE geofences (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  floor INTEGER,                    -- NULL = applies to all floors
  geojson JSONB NOT NULL,           -- GeoJSON Polygon
  zone_type TEXT DEFAULT 'safe',    -- 'safe' | 'danger' | 'bonus'
  warning_buffer_m REAL DEFAULT 5,  -- Warning ring width in meters
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 4. Safety Warning System

### 4.1 Walking + AR Detection via Accelerometer

Detect when a child is walking while viewing AR content, and show safety warnings.

**Step Detection Algorithm** ([Reference](https://medium.com/@farissyariati/implement-a-simple-step-detection-algorithm-e6bfdcf8d669)):

```javascript
class WalkingDetector {
  constructor() {
    this.alpha = 0.9;           // Low-pass filter coefficient
    this.smoothedZ = 0;
    this.stepThresholdHigh = 1.2;  // m/s^2 above gravity
    this.stepThresholdLow = -0.8;
    this.lastStepTime = 0;
    this.minStepInterval = 250;    // ms (max 4 steps/sec)
    this.isAboveThreshold = false;
    this.stepCount = 0;
    this.recentSteps = [];         // Timestamps of recent steps
    this.isWalking = false;
  }

  processMotion(event) {
    const acc = event.accelerationIncludingGravity;
    if (!acc) return;

    // Low-pass filter on Z-axis (vertical)
    this.smoothedZ = this.alpha * this.smoothedZ + (1 - this.alpha) * acc.z;

    // Remove gravity (~9.8) to get movement acceleration
    const movement = this.smoothedZ - 9.8;

    // Peak detection
    const now = Date.now();
    if (movement > this.stepThresholdHigh && !this.isAboveThreshold) {
      this.isAboveThreshold = true;
    } else if (movement < this.stepThresholdLow && this.isAboveThreshold) {
      this.isAboveThreshold = false;

      // Step detected
      if (now - this.lastStepTime > this.minStepInterval) {
        this.lastStepTime = now;
        this.stepCount++;
        this.recentSteps.push(now);

        // Keep only last 5 seconds of steps
        this.recentSteps = this.recentSteps.filter(t => now - t < 5000);
      }
    }

    // Walking = 2+ steps in last 3 seconds
    const recentCount = this.recentSteps.filter(t => now - t < 3000).length;
    this.isWalking = recentCount >= 2;

    return this.isWalking;
  }
}
```

**iOS Permission requirement** (iOS 13+):

```javascript
async function requestMotionPermission() {
  // iOS requires explicit permission from a user gesture
  if (typeof DeviceMotionEvent.requestPermission === 'function') {
    try {
      const permission = await DeviceMotionEvent.requestPermission();
      if (permission !== 'granted') {
        console.warn('Motion permission denied');
        return false;
      }
    } catch (err) {
      console.error('Motion permission error:', err);
      return false;
    }
  }

  // Start listening
  window.addEventListener('devicemotion', (event) => {
    walkingDetector.processMotion(event);
  });

  return true;
}

// MUST be called from a button click handler (user gesture)
document.getElementById('start-game-btn').addEventListener('click', async () => {
  await requestMotionPermission();
});
```

### 4.2 Safety Overlay Design

```
+------------------------------------------+
|  ⚠️ WATCH YOUR SURROUNDINGS! ⚠️          |
|                                          |
|  You're walking while looking at the     |
|  screen. Please look up and check        |
|  around you before continuing.           |
|                                          |
|  [ I've checked! Continue ▶ ]            |
+------------------------------------------+
|  ███████████████████ (auto-dismiss 3s)   |
+------------------------------------------+
```

**Trigger rules**:

| Trigger | Condition | Overlay Type |
|---|---|---|
| Walking + AR active | `isWalking && arSceneVisible` for >3 sec | Full overlay, blocks AR |
| Periodic reminder | Every 2 minutes during AR viewing | Brief toast (auto-dismiss 3s) |
| Stairway proximity | Within 3m of stairway marker | Persistent warning until clear |
| Boundary approach | In warning zone | Directional arrow overlay |

```javascript
class SafetyOverlayManager {
  constructor() {
    this.lastPeriodicWarning = 0;
    this.periodicInterval = 120000; // 2 minutes
    this.walkingWhileARStart = null;
    this.walkingThreshold = 3000;   // 3 seconds of walking + AR
  }

  check(isWalking, isARActive, position) {
    const now = Date.now();

    // Walking + AR detection
    if (isWalking && isARActive) {
      if (!this.walkingWhileARStart) {
        this.walkingWhileARStart = now;
      } else if (now - this.walkingWhileARStart > this.walkingThreshold) {
        this.showWalkingWarning();
        this.walkingWhileARStart = null; // Reset after showing
      }
    } else {
      this.walkingWhileARStart = null;
    }

    // Periodic reminder
    if (isARActive && now - this.lastPeriodicWarning > this.periodicInterval) {
      this.showPeriodicReminder();
      this.lastPeriodicWarning = now;
    }
  }

  showWalkingWarning() {
    // Full-screen overlay that requires tap to dismiss
    showOverlay({
      type: 'WALKING_WARNING',
      message: '걸으면서 화면을 보고 있어요!\n주변을 확인하세요! 👀',
      blocking: true,
      haptic: true
    });
  }

  showPeriodicReminder() {
    // Auto-dismissing toast
    showOverlay({
      type: 'PERIODIC_REMINDER',
      message: '주변을 한번 확인하세요! 🔍',
      blocking: false,
      duration: 3000,
      haptic: true
    });
  }
}
```

### 4.3 Haptic Feedback: iOS vs Android

| Feature | Android (Chrome) | iOS (Safari) |
|---|---|---|
| `navigator.vibrate()` | Fully supported | **Not reliably supported** as of early 2026. iOS 18 introduced limited haptic support for checkbox elements but standard Vibration API remains unofficial. |
| Pattern vibration | `vibrate([200, 100, 200])` works | Not available |
| Workaround | N/A | Use [ios-haptics](https://github.com/tijnjh/ios-haptics) library or CSS `input[switch]` hack |

```javascript
function triggerHaptic(pattern = 'warning') {
  const patterns = {
    warning: [200, 100, 200, 100, 200],  // Three pulses
    gentle: [100],                         // Single short pulse
    boundary: [500, 200, 500]              // Two long pulses
  };

  // Android: standard Vibration API
  if ('vibrate' in navigator) {
    navigator.vibrate(patterns[pattern]);
    return;
  }

  // iOS fallback: audio feedback
  // Play a short beep sound instead
  playAlertSound(pattern);
}
```

**Recommendation**: Design safety warnings to be **primarily visual and auditory**. Haptic feedback is a nice-to-have enhancement for Android users but cannot be relied upon cross-platform.

### 4.4 Stairway / Road Proximity Warnings

Pre-register danger zones in the admin panel (same Leaflet interface as geofences but with `zone_type: 'danger'`).

```javascript
const DANGER_ZONES = [
  { id: 'stairs-1f-east', type: 'stairway',
    position: { lat: 37.5665, lng: 126.9780 }, radius: 3 },
  { id: 'stairs-1f-west', type: 'stairway',
    position: { lat: 37.5667, lng: 126.9778 }, radius: 3 },
  { id: 'road-south', type: 'road',
    polygon: [[...]], buffer: 5 }
];

function checkDangerZones(playerLat, playerLng, floor) {
  for (const zone of DANGER_ZONES) {
    if (zone.floor && zone.floor !== floor) continue;

    const distance = haversineDistance(
      { lat: playerLat, lng: playerLng },
      zone.position
    );

    if (distance < zone.radius) {
      return {
        danger: true,
        type: zone.type,
        message: zone.type === 'stairway'
          ? '계단 근처예요! 화면에서 눈을 떼고 조심하세요!'
          : '도로 근처예요! 반드시 멈추고 주변을 살피세요!'
      };
    }
  }
  return { danger: false };
}
```

---

## 5. Korean Privacy Law for Children's Location Data

### 5.1 Applicable Laws

Two primary laws govern location data collection from children in Korea:

1. **개인정보 보호법 (PIPA, Personal Information Protection Act)** — General personal data rules, including special protections for children under 14. ([Full text](https://elaw.klri.re.kr/eng_service/lawView.do?hseq=62389&lang=ENG))

2. **위치정보의 보호 및 이용 등에 관한 법률 (LIA, Location Information Act)** — Specific rules for collecting and using location data. ([법령 참고](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=277359))

### 5.2 Requirements for Children Under 14

Under PIPA and the [PIPC Guidelines for Children's Personal Information](https://www.kimchang.com/en/insights/detail.kc?sch_section=4&idx=25476):

| Requirement | Detail |
|---|---|
| **Legal guardian consent (법정대리인 동의)** | **Mandatory** before collecting any personal information from children under 14, including GPS location data |
| **Consent verification method** | Must use one of 8 approved methods (see below) |
| **Clear language** | Privacy notices must use language "clear and easy for children to understand" |
| **Separate privacy policy** | Recommended to have child-specific privacy policy alongside adult version |
| **No nudge technology** | Prohibited from using UI patterns that induce excessive data sharing |
| **Location tracking default OFF** | Location tracking must be **disabled by default**; child must clearly know when tracking is active |
| **No targeted advertising** | Prohibited for children under 14, even with consent |
| **Data minimization** | Collect only what is strictly necessary for the service |

### 5.3 Approved Parental Consent Verification Methods

The following 8 methods are legally recognized ([생활법령정보 참고](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=1702&ccfNo=2&cciNo=1&cnpClsNo=2)):

1. SMS notification confirming consent
2. Credit/debit card information verification
3. Mobile phone (본인인증) authentication
4. Signed written document (mail/fax)
5. Email exchange with verification
6. Dual phone number verification
7. i-PIN verification
8. Other methods approved by regulatory authority

**Recommended for church VBS**: **Method 4 (signed document)** or **Method 5 (email exchange)**. These are simplest for a church event. Have parents sign a physical consent form during VBS registration that includes the digital privacy terms.

### 5.4 Consent Form Must Include

Per LIA Article 18 ([참고](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=1702&ccfNo=2&cciNo=1&cnpClsNo=2)):

1. Name, address, phone of the data controller (church)
2. Rights of the data subject (child/guardian) and how to exercise them
3. Services to be provided (AR treasure hunt game)
4. Purpose of location data collection ("to enable location-based AR gameplay within church premises")
5. Retention period for location data and collection confirmation records
6. Whether location data will be provided to third parties (specify: no)
7. Collection method ("GPS via device web browser, QR code scanning")

### 5.5 Data Retention and Deletion

| Rule | Requirement |
|---|---|
| **Location data retention** | Must specify period in consent form; delete when purpose is fulfilled |
| **Event-scoped recommendation** | Retain GPS data only during VBS event period; auto-delete within 7 days post-event |
| **Guardian info for consent** | Destroy immediately after verifying consent (keep only consent record) |
| **Consent records** | Retain until the child's account is deleted or service ends |
| **Right to deletion** | Guardian can request deletion at any time; must comply "without delay" |
| **Auto-purge** | Implement scheduled job to purge all player location data 7 days after event end |

### 5.6 Penalties for Non-Compliance

| Violation | Penalty |
|---|---|
| Collecting child's location data without guardian consent | Up to 10,000,000 KRW fine |
| Unauthorized collection of personal location data | Up to 5 years imprisonment or 50,000,000 KRW fine |
| Corporate liability for employee violations | Up to 50,000,000 KRW fine |
| Failure to disclose terms of service | Up to 10,000,000 KRW fine |

### 5.7 Location-Based Service Registration

Under LIA, operating a location-based service requires **reporting to the Korea Communications Commission** (방송통신위원회).

**Key question for the church**: Is a one-time VBS event a "위치기반서비스사업"?

- If the app collects GPS data from users to provide location-based features, it technically qualifies as a location-based service.
- **Small business exemption**: Small businesses (소상공인) get a 1-month grace period for pre-registration, but churches are not classified as 소상공인.
- **Recommendation**: Since this is a **non-commercial, temporary church event**, consult with the [위치정보지원센터](https://www.lbsc.kr) to confirm whether registration is required. An alternative approach: process all location data **client-side only** (never send raw GPS to server), which may exempt from LIA registration since no "collection" occurs server-side.

### 5.8 Privacy-by-Design Implementation

```mermaid
flowchart TD
    A[App Install/First Open] --> B{User age check}
    B -->|Under 14| C[Request parent email/phone]
    C --> D[Send consent verification]
    D --> E{Parent consents?}
    E -->|Yes| F[Enable location features]
    E -->|No/Timeout 5 days| G[Delete parent info\nDisable location features\nAllow QR-only mode]
    F --> H[During Event: GPS client-side only]
    H --> I[Event Ends]
    I --> J[Auto-purge all location data\nwithin 7 days]
    B -->|14 or older| K[Standard consent flow]
    K --> F
```

**Client-side-only GPS architecture** (recommended):
- GPS data never leaves the device
- Only treasure discovery events (treasure_id, timestamp) are sent to server
- No raw coordinates stored in Supabase
- Geofence checking runs entirely in browser
- This significantly reduces privacy compliance burden

---

## 6. Supabase Free Tier Constraints

### 6.1 Free Tier Limits (as of 2026)

| Resource | Free Tier Limit | Pro Tier ($25/mo) |
|---|---|---|
| **Projects** | 2 | Unlimited |
| **Database size** | 500 MB | 8 GB (expandable) |
| **Database egress** | 5 GB/month | 250 GB/month |
| **File storage** | 1 GB | 100 GB |
| **Storage egress** | 5 GB/month | 250 GB/month |
| **Auth users** | 50,000 MAU | 100,000 MAU |
| **Edge Functions** | 500,000 invocations/month | 2,000,000/month |
| **Realtime concurrent connections** | **200** | 500 (10,000+ without spend cap) |
| **Realtime messages/sec** | **100** | 500 |
| **Realtime channel joins/sec** | 100 | 500 |
| **Broadcast payload** | 256 KB | 3,000 KB |
| **Postgres change payload** | 1,024 KB | 1,024 KB |
| **Presence keys/object** | 10 | 10 |
| **Backups** | None | Daily |
| **SLA** | None | None (Team plan has SLA) |

Sources: [Supabase Pricing](https://supabase.com/pricing), [Realtime Limits Docs](https://supabase.com/docs/guides/realtime/limits)

### 6.2 Critical Constraint: 7-Day Inactivity Pause

Free tier projects are **automatically paused after 7 days of inactivity**. When paused:
- Database is inaccessible
- All connections fail
- Must manually unpause from dashboard

**Mitigation strategies**:
1. **GitHub Actions keepalive** ([Reference](https://github.com/travisvn/supabase-pause-prevention)): Schedule a cron job to ping the database every 6 days
2. **Use Pro tier during event**: Upgrade to Pro ($25/month) for the VBS month, downgrade after
3. **Pre-event testing**: Ensure the project is active in the week before VBS

```yaml
# .github/workflows/supabase-keepalive.yml
name: Supabase Keepalive
on:
  schedule:
    - cron: '0 0 */5 * *'  # Every 5 days
jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - name: Ping Supabase
        run: |
          curl -s "${{ secrets.SUPABASE_URL }}/rest/v1/" \
            -H "apikey: ${{ secrets.SUPABASE_ANON_KEY }}" \
            -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}"
```

### 6.3 Capacity Analysis for Church Event (50-200 Users)

```mermaid
pie title Estimated Database Usage (500 MB budget)
    "Game state & config" : 5
    "Player profiles" : 10
    "Treasure discoveries" : 15
    "Mission completions" : 20
    "Team scores" : 5
    "Geofence definitions" : 2
    "Audit/logs" : 30
    "Buffer (unused)" : 413
```

| Resource | Estimated Usage | Free Tier | Verdict |
|---|---|---|---|
| **Concurrent connections** | 50-200 players + admin panel | 200 limit | **TIGHT at 200 users** — use connection pooling |
| **Messages/sec** | Score updates, treasure finds, ~2-5/sec average, peaks ~30/sec | 100/sec | Sufficient with batching |
| **Database size** | ~50-80 MB (see breakdown) | 500 MB | Comfortable |
| **File storage** | 3D models (~50 MB), photos (~200 MB) | 1 GB | Manageable if models are optimized |
| **Storage egress** | 200 users x 50 MB models = 10 GB | 5 GB/month | **EXCEEDS** — use CDN/external hosting for 3D models |
| **Auth users** | 200 | 50,000 | Comfortable |
| **Edge Functions** | Score validation ~10K calls/day x 3 days = 30K | 500K/month | Comfortable |

### 6.4 Recommendations

1. **3D Model Hosting**: Do NOT store .glb/.gltf files in Supabase Storage. Use a CDN or bundle them with the PWA via Service Worker cache. This avoids the 5 GB egress limit entirely.

2. **Connection Pooling**: Supabase uses PgBouncer. Use `supabase-js` client which handles connection pooling automatically. For 200 concurrent users:
   - Each browser tab holds 1 Realtime connection
   - 200 concurrent = exactly at the limit
   - **Mitigation**: Use Realtime channels efficiently — 1 channel per game room, not per player

3. **Realtime Architecture**:
   ```
   Channel: "game:{game_id}" — All players subscribe
   Channel: "team:{team_id}" — Team-specific updates
   Channel: "admin" — Scoreboard, announcements

   Total channels per player: 3
   Total unique channels: 1 (game) + N (teams) + 1 (admin) ≈ 10-15
   ```

4. **Upgrade Strategy**: If expecting >150 concurrent users, upgrade to Pro tier for the event month ($25). The 500 concurrent Realtime connections and 250 GB egress provide comfortable headroom.

5. **Database Size Optimization**:
   - Do not store raw GPS coordinates server-side (privacy + storage benefit)
   - Use JSONB columns for flexible event data instead of wide tables
   - Implement TTL-based cleanup for ephemeral data (session logs, temporary scores)

---

## 7. Offline-First Architecture

### 7.1 Service Worker Caching Strategies

```mermaid
flowchart LR
    subgraph Strategies
        CF[CacheFirst]
        NF[NetworkFirst]
        SWR[StaleWhileRevalidate]
        NO[NetworkOnly]
    end

    CF --> |3D Models .glb/.gltf| A1[Large, rarely change]
    CF --> |App Shell HTML/CSS/JS| A2[Core UI]
    CF --> |QR marker database| A3[Changes only pre-event]
    NF --> |Game state| B1[Must be fresh when online]
    NF --> |Leaderboard| B2[Real-time but degradable]
    SWR --> |Treasure metadata| C1[Show cached, update bg]
    SWR --> |Player profile| C2[Show stale OK briefly]
    NO --> |Score submission| D1[Must reach server]
    NO --> |Auth tokens| D2[Cannot cache]
```

| Resource Type | Strategy | Cache Name | TTL | Size Estimate |
|---|---|---|---|---|
| App shell (HTML, CSS, JS) | CacheFirst | `app-shell-v1` | Until version bump | ~2 MB |
| 3D models (.glb, .gltf) | CacheFirst | `3d-models-v1` | Event duration | ~30-50 MB |
| Images, icons, fonts | CacheFirst | `static-assets-v1` | Event duration | ~5 MB |
| Treasure/mission data | StaleWhileRevalidate | `game-data-v1` | 5 min | ~500 KB |
| Leaderboard | NetworkFirst (3s timeout) | `dynamic-v1` | 30 sec | ~10 KB |
| API calls (POST) | NetworkOnly + Queue | N/A | N/A | N/A |

**Implementation**:

```javascript
// service-worker.js
const CACHE_VERSIONS = {
  shell: 'app-shell-v1',
  models: '3d-models-v1',
  static: 'static-assets-v1',
  game: 'game-data-v1',
  dynamic: 'dynamic-v1'
};

// Pre-cache on install
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_VERSIONS.shell).then((cache) => {
      return cache.addAll([
        '/',
        '/index.html',
        '/app.js',
        '/styles.css',
        '/manifest.json'
      ]);
    })
  );
});

// Route-based strategy selection
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);

  // 3D Models: CacheFirst
  if (url.pathname.match(/\.(glb|gltf|bin)$/)) {
    event.respondWith(cacheFirst(event.request, CACHE_VERSIONS.models));
    return;
  }

  // Game data API: StaleWhileRevalidate
  if (url.pathname.startsWith('/api/game/')) {
    event.respondWith(staleWhileRevalidate(event.request, CACHE_VERSIONS.game));
    return;
  }

  // Leaderboard: NetworkFirst with 3s timeout
  if (url.pathname.startsWith('/api/leaderboard')) {
    event.respondWith(networkFirst(event.request, CACHE_VERSIONS.dynamic, 3000));
    return;
  }

  // POST requests: attempt network, queue if offline
  if (event.request.method === 'POST') {
    event.respondWith(networkWithOfflineQueue(event.request));
    return;
  }

  // Everything else: CacheFirst
  event.respondWith(cacheFirst(event.request, CACHE_VERSIONS.shell));
});

// Strategy implementations
async function cacheFirst(request, cacheName) {
  const cached = await caches.match(request);
  if (cached) return cached;

  const response = await fetch(request);
  const cache = await caches.open(cacheName);
  cache.put(request, response.clone());
  return response;
}

async function networkFirst(request, cacheName, timeout) {
  try {
    const response = await Promise.race([
      fetch(request),
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('timeout')), timeout)
      )
    ]);
    const cache = await caches.open(cacheName);
    cache.put(request, response.clone());
    return response;
  } catch {
    return caches.match(request);
  }
}

async function staleWhileRevalidate(request, cacheName) {
  const cache = await caches.open(cacheName);
  const cached = await cache.match(request);

  const fetchPromise = fetch(request).then((response) => {
    cache.put(request, response.clone());
    return response;
  });

  return cached || fetchPromise;
}
```

### 7.2 IndexedDB Offline Action Queue

When the device is offline, game actions (treasure finds, mission completions, photo uploads) are queued in IndexedDB and synced when connectivity returns.

```javascript
// offline-queue.js
const DB_NAME = 'treasureHuntOffline';
const DB_VERSION = 1;
const STORE_NAME = 'actionQueue';

function openDB() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, DB_VERSION);

    request.onupgradeneeded = (event) => {
      const db = event.target.result;
      if (!db.objectStoreNames.contains(STORE_NAME)) {
        const store = db.createObjectStore(STORE_NAME, {
          keyPath: 'id',
          autoIncrement: true
        });
        store.createIndex('status', 'status', { unique: false });
        store.createIndex('timestamp', 'timestamp', { unique: false });
      }
    };

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

// Queue an action for later sync
async function queueAction(action) {
  const db = await openDB();
  const tx = db.transaction(STORE_NAME, 'readwrite');

  tx.objectStore(STORE_NAME).add({
    type: action.type,        // 'TREASURE_FOUND' | 'MISSION_COMPLETE' | 'PHOTO_UPLOAD'
    payload: action.payload,
    timestamp: Date.now(),
    status: 'pending',        // 'pending' | 'syncing' | 'synced' | 'failed'
    retryCount: 0,
    clientId: crypto.randomUUID()  // For deduplication
  });

  return new Promise((resolve, reject) => {
    tx.oncomplete = resolve;
    tx.onerror = reject;
  });
}

// Get all pending actions
async function getPendingActions() {
  const db = await openDB();
  const tx = db.transaction(STORE_NAME, 'readonly');
  const index = tx.objectStore(STORE_NAME).index('status');
  const request = index.getAll('pending');

  return new Promise((resolve, reject) => {
    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

// Mark action as synced
async function markSynced(id) {
  const db = await openDB();
  const tx = db.transaction(STORE_NAME, 'readwrite');
  const store = tx.objectStore(STORE_NAME);
  const item = await new Promise(r => {
    store.get(id).onsuccess = (e) => r(e.target.result);
  });
  item.status = 'synced';
  item.syncedAt = Date.now();
  store.put(item);
}

// Sync all pending actions to server
async function syncPendingActions() {
  const pending = await getPendingActions();

  for (const action of pending) {
    try {
      const response = await fetch('/api/sync', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          clientId: action.clientId,  // Server uses this for dedup
          type: action.type,
          payload: action.payload,
          clientTimestamp: action.timestamp
        })
      });

      if (response.ok) {
        await markSynced(action.id);
      } else if (response.status === 409) {
        // Conflict: server has newer data
        // Apply server version (server-timestamp-wins)
        const serverData = await response.json();
        await handleConflict(action, serverData);
        await markSynced(action.id);
      } else if (response.status >= 500) {
        // Server error: retry later
        await incrementRetry(action.id);
      }
    } catch (err) {
      // Network error: will retry on next sync
      console.warn('Sync failed for action:', action.id, err);
    }
  }
}
```

### 7.3 Background Sync API

**Browser Support**:

| Browser | Background Sync | Periodic Background Sync |
|---|---|---|
| Chrome (Android) | Supported | Supported (origin trial) |
| Edge | Supported | Supported |
| Firefox | Not supported | Not supported |
| Safari (iOS) | **Not supported** | **Not supported** |
| Samsung Internet | Supported | Not supported |

Source: [LambdaTest Compatibility](https://www.lambdatest.com/web-technologies/background-sync), [PWA iOS Limitations Guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide)

**iOS Safari critical limitations**:
- No Background Sync API at all
- 7-day script-writable storage cap (data deleted if PWA not opened for 7 days)
- ~50 MB cache quota (vs Chrome's hundreds of MB)
- Service workers cannot run when app is not in foreground
- Clearing Safari history also clears PWA storage

**Implementation with iOS fallback**:

```javascript
// Register Background Sync (where supported)
async function registerBackgroundSync() {
  if ('serviceWorker' in navigator && 'SyncManager' in window) {
    try {
      const registration = await navigator.serviceWorker.ready;
      await registration.sync.register('sync-game-actions');
      console.log('Background Sync registered');
    } catch (err) {
      console.warn('Background Sync registration failed:', err);
      fallbackSync();
    }
  } else {
    // iOS Safari fallback
    fallbackSync();
  }
}

// Service Worker: handle sync event
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-game-actions') {
    event.waitUntil(syncPendingActions());
  }
});

// Fallback: sync when app becomes visible or online
function fallbackSync() {
  // Sync when network comes back
  window.addEventListener('online', () => {
    syncPendingActions();
  });

  // Sync when app comes to foreground
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'visible' && navigator.onLine) {
      syncPendingActions();
    }
  });

  // Sync on every significant user action (belt and suspenders)
  window.addEventListener('treasure-found', () => {
    if (navigator.onLine) {
      syncPendingActions();
    }
  });
}
```

### 7.4 Conflict Resolution: Server Timestamp Wins

For a VBS treasure hunt, Last-Writer-Wins (LWW) with server timestamps is the appropriate strategy. The game is **not collaborative editing** — it's event-based (found treasure, completed mission), so conflicts are rare and losses are acceptable.

```javascript
// Server-side conflict resolution (Supabase Edge Function)
// POST /api/sync
async function handleSync(req) {
  const { clientId, type, payload, clientTimestamp } = req.body;

  // Deduplication: check if this clientId was already processed
  const existing = await supabase
    .from('game_events')
    .select('id, server_timestamp')
    .eq('client_id', clientId)
    .single();

  if (existing.data) {
    // Already synced — return existing data (idempotent)
    return { status: 200, data: existing.data };
  }

  // Check for logical conflicts
  if (type === 'TREASURE_FOUND') {
    const treasure = await supabase
      .from('treasures')
      .select('found_by, found_at')
      .eq('id', payload.treasureId)
      .single();

    if (treasure.data?.found_by) {
      // Treasure already found by another player
      if (treasure.data.found_at < clientTimestamp) {
        // Server version is earlier — server wins
        return {
          status: 409,
          data: {
            winner: treasure.data.found_by,
            found_at: treasure.data.found_at,
            message: 'This treasure was already found!'
          }
        };
      }
    }
  }

  // No conflict — insert
  const result = await supabase
    .from('game_events')
    .insert({
      client_id: clientId,
      type,
      payload,
      client_timestamp: new Date(clientTimestamp),
      server_timestamp: new Date()
    });

  return { status: 200, data: result.data };
}
```

**Conflict resolution rules**:

| Event Type | Conflict Scenario | Resolution |
|---|---|---|
| TREASURE_FOUND | Two players find same treasure offline | First server_timestamp wins; second gets "already found" |
| MISSION_COMPLETE | Same mission completed twice | Idempotent (deduplicate by clientId) |
| SCORE_UPDATE | Offline score differs from server | Server score is authoritative |
| PHOTO_UPLOAD | Duplicate upload | Deduplicate by clientId; keep first |

### 7.5 Complete Offline-First Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client (PWA)"]
        UI[Game UI / AR Scene]
        SW[Service Worker]
        IDB[(IndexedDB<br/>Offline Queue)]
        Cache[(Cache Storage<br/>Static Assets + 3D Models)]

        UI -->|Game Action| IDB
        UI -->|Fetch| SW
        SW -->|Static| Cache
        SW -->|API Call| QUEUE
        QUEUE{Online?}
        QUEUE -->|Yes| API
        QUEUE -->|No| IDB
    end

    subgraph Server["Supabase"]
        API[Edge Functions]
        DB[(PostgreSQL)]
        RT[Realtime]
        STORE[Storage]

        API --> DB
        RT --> DB
    end

    IDB -->|Background Sync<br/>or Visibility Change| API
    RT -->|Score Updates<br/>Announcements| UI

    subgraph CDN["CDN (External)"]
        MODELS[3D Models<br/>.glb files]
    end

    SW -->|CacheFirst| MODELS
```

### 7.6 iOS-Specific Mitigations

| iOS Limitation | Mitigation |
|---|---|
| 50 MB cache quota | Pre-cache only essential 3D models (~30 MB); lazy-load others |
| 7-day storage expiration | Re-cache assets on every app open; VBS is typically 3-5 days so this is acceptable |
| No Background Sync | Use `online` + `visibilitychange` events for foreground sync |
| No persistent notifications | Show in-app sync status indicator |
| Service worker killed in background | Accept; sync only when app is visible |
| History clear kills PWA data | Instruct parents not to clear Safari data during VBS |

### 7.7 Data Flow: Offline Treasure Discovery

```mermaid
sequenceDiagram
    participant Player
    participant PWA as PWA (Client)
    participant IDB as IndexedDB
    participant SW as Service Worker
    participant API as Supabase API

    Player->>PWA: Finds treasure (AR interaction)
    PWA->>PWA: Validate locally (GPS proximity + QR)

    alt Online
        PWA->>API: POST /api/treasure-found
        API->>API: Validate + record
        API-->>PWA: 200 OK {points, rank}
        PWA->>Player: "Found! +50 points"
    else Offline
        PWA->>IDB: Queue {TREASURE_FOUND, id, timestamp}
        PWA->>Player: "Found! +50 points (syncing...)"
        Note over IDB: Stored with status: pending

        Note over SW: Later, when online...
        SW->>IDB: Get pending actions
        IDB-->>SW: [{TREASURE_FOUND, ...}]
        SW->>API: POST /api/sync (batch)
        API->>API: Deduplicate by clientId
        API-->>SW: 200 OK
        SW->>IDB: Mark synced
        SW->>PWA: postMessage({type: 'SYNC_COMPLETE'})
        PWA->>Player: Update "syncing..." → checkmark
    end
```

---

## Cross-Cutting Concerns Summary

### iOS vs Android Comparison Matrix

| Feature | Android (Chrome) | iOS (Safari) | Fallback Strategy |
|---|---|---|---|
| GPS Accuracy | 3-5m outdoor | 3-5m outdoor | Same |
| GPS Indoor | 10-30m | 10-30m | QR calibration for both |
| `watchPosition` | Full support | Full support (throttled in bg) | `visibilitychange` handler |
| `DeviceMotionEvent` | Auto-granted | Requires `requestPermission()` from user gesture | Feature-detect + permission button |
| `navigator.vibrate()` | Full support | **Not reliably supported** | Audio + visual fallback |
| Background Sync | Supported | **Not supported** | `online` + `visibilitychange` events |
| Service Worker cache | ~200+ MB quota | ~50 MB quota | Prioritize essential assets |
| Cache persistence | Persistent until cleared | 7-day expiration | Re-cache on every launch |
| Push notifications | Full support | iOS 16.4+ (home screen only) | In-app notifications |
| IndexedDB | Full support | Full support (7-day limit) | VBS duration is <7 days |
| `BarcodeDetector` (native) | Chrome 83+ | Not supported | qr-scanner WASM fallback |

### Technology Stack Recommendation

```
Position Layer:
├── GPS: Web Geolocation API (watchPosition)
├── Filtering: EMA smoothing (k=0.3) + accuracy threshold (20m)
├── Indoor: QR code calibration (qr-scanner library)
└── State: GPS_ONLY → CALIBRATED → DRIFT → RE_SCAN

Safety Layer:
├── Geofencing: @turf/boolean-point-in-polygon + Leaflet.draw admin
├── Walking Detection: DeviceMotionEvent + step counter algorithm
├── Warnings: Visual overlay (primary) + audio (secondary) + haptic (Android bonus)
└── Danger Zones: Pre-registered stairway/road polygons

Data Layer:
├── Offline Queue: IndexedDB action queue + deduplication
├── Caching: Service Worker (CacheFirst for models, NetworkFirst for game data)
├── Sync: Background Sync API (Android) + visibility fallback (iOS)
├── Conflict: Server-timestamp-wins (LWW)
└── Backend: Supabase free tier (200 concurrent, 500MB DB, 1GB storage)

Privacy Layer:
├── GPS: Client-side only processing (never send raw coords to server)
├── Consent: Parent written consent for under-14 (법정대리인 동의)
├── Retention: Auto-purge 7 days post-event
└── Registration: Consult 위치정보지원센터 for LBS reporting
```

---

## Sources

### GPS & Geolocation
- [MDN: GeolocationCoordinates.accuracy](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy)
- [MDN: Geolocation.watchPosition()](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/watchPosition)
- [DEV: Accurate Position from Geolocation API](https://dev.to/3dayweek/how-to-get-an-accurate-position-estimate-from-the-geolocation-api-in-javascript-1njf)
- [AR.js Location-Based Documentation](https://ar-js-org.github.io/AR.js-Docs/location-based/)
- [KalmanJS Library](https://github.com/wouterbulten/kalmanjs)
- [GPS Jitter Research Paper](https://arxiv.org/pdf/1803.08325)

### QR Code Scanning
- [qr-scanner (Nimiq)](https://github.com/nimiq/qr-scanner)
- [html5-qrcode](https://github.com/mebjas/html5-qrcode)
- [ZXing Browser](https://github.com/zxing-js/browser)
- [QR-Maps Indoor Positioning](https://www.researchgate.net/publication/252000031_QR-Maps_An_efficient_tool_for_indoor_user_location_based_on_QR-Codes_and_Google_maps)

### Geofencing
- [Turf.js booleanPointInPolygon](https://turfjs.org/docs/api/booleanPointInPolygon)
- [Leaflet.draw Documentation](https://leaflet.github.io/Leaflet.draw/docs/leaflet-draw-latest.html)
- [Leaflet.PointInPolygon](https://github.com/hayeswise/Leaflet.PointInPolygon)
- [Geofencing with Leaflet and Turf](https://observablehq.com/@danylaksono/geofencing-with-leafletjs-and-turf)

### Safety & Motion Detection
- [MDN: DeviceMotionEvent](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent)
- [Step Detection Algorithm](https://medium.com/@farissyariati/implement-a-simple-step-detection-algorithm-e6bfdcf8d669)
- [Step Detection Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC9586317/)
- [iOS DeviceMotion Permission](https://dev.to/li/how-to-requestpermission-for-devicemotion-and-deviceorientation-events-in-ios-13-46g2)
- [navigator.vibrate() iOS Status](https://github.com/mdn/browser-compat-data/issues/29166)
- [ios-haptics Library](https://github.com/tijnjh/ios-haptics)

### Korean Privacy Law
- [개인정보보호위원회 아동 가이드라인 (Kim & Chang)](https://www.kimchang.com/en/insights/detail.kc?sch_section=4&idx=25476)
- [위치정보 수집 동의 요건 (생활법령정보)](https://www.easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=1702&ccfNo=2&cciNo=1&cnpClsNo=2)
- [위치정보법 전문 (국가법령정보센터)](https://www.law.go.kr/LSW/lsInfoP.do?lsiSeq=277359)
- [PIPA English Translation](https://elaw.klri.re.kr/eng_service/lawView.do?hseq=62389&lang=ENG)
- [아동 개인정보 가이드라인 PDF](https://www.cisp.or.kr/wp-content/uploads/2022/08/%EC%95%84%EB%8F%99%EC%B2%AD%EC%86%8C%EB%85%84-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EB%B3%B4%ED%98%B8-%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8%EC%B5%9C%EC%A2%85.pdf)
- [South Korea Child Data Protection Amendments (IAPP)](https://iapp.org/news/a/south-korea-amends-child-data-protection-laws/)

### Supabase
- [Supabase Pricing](https://supabase.com/pricing)
- [Supabase Realtime Limits](https://supabase.com/docs/guides/realtime/limits)
- [Supabase Billing Documentation](https://supabase.com/docs/guides/platform/billing-on-supabase)
- [Supabase Pause Prevention](https://github.com/travisvn/supabase-pause-prevention)
- [Supabase Pricing Breakdown 2026](https://www.metacto.com/blogs/the-true-cost-of-supabase-a-comprehensive-guide-to-pricing-integration-and-maintenance)

### Offline-First & PWA
- [PWA iOS Limitations 2026](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide)
- [Advanced PWA: Offline, Push & Background Sync](https://rishikc.com/articles/advanced-pwa-features-offline-push-background-sync/)
- [Smart Caching for PWA with Service Workers and IndexedDB](https://dev.to/pablo_74/production-ready-smart-caching-for-pwa-with-service-workers-and-indexeddb-43c5)
- [Offline Sync Conflict Resolution Patterns (2026)](https://www.sachith.co.uk/offline-sync-conflict-resolution-patterns-architecture-trade%E2%80%91offs-practical-guide-feb-19-2026/)
- [Background Sync Browser Compatibility](https://www.lambdatest.com/web-technologies/background-sync)
- [Offline-First PWAs: Caching Strategies](https://www.magicbell.com/blog/offline-first-pwas-service-worker-caching-strategies)
- [Offline-First with IndexedDB and Supabase](https://oluwadaprof.medium.com/building-an-offline-first-pwa-notes-app-with-next-js-indexeddb-and-supabase-f861aa3a06f9)
