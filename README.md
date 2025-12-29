# 2026 Holographic Particle System

An interactive 3D particle system that morphs between text ("Bye 2025" → "Welcome 2026") and responds to hand gestures in real-time using computer vision and GPU-accelerated graphics.

## 🎯 Overview

This project combines cutting-edge web technologies to create a holographic particle experience controlled entirely through hand gestures. Spread your hands to expand the particles outward; close your fists to compress them toward the center.

## 🚀 Technologies

### **Three.js (v0.160.0)**

- **Purpose**: 3D rendering engine built on WebGL
- **Usage**: Scene management, camera controls, particle system rendering
- **Why**: Industry-standard library for WebGL abstraction, excellent performance
- **Key Features Used**:
  - `BufferGeometry` for efficient particle storage
  - `ShaderMaterial` for custom GPU shaders
  - `Points` rendering mode for particle systems
  - `FontLoader` & `TextGeometry` for 3D text generation

### **WebGL & GLSL Shaders**

- **Purpose**: Direct GPU programming for high-performance graphics
- **Usage**: Custom vertex and fragment shaders for 15,000+ particles
- **Why**: CPU-based particle animation would bottleneck; GPU processes all particles in parallel
- **Implementation**:
  - **Vertex Shader**: Handles morphing, expansion, noise, and screen positioning
  - **Fragment Shader**: Renders soft circular particles with alpha blending
  - **Simplex Noise**: Procedural noise algorithm for organic particle movement

### **MediaPipe Hands**

- **Purpose**: Real-time hand tracking and gesture recognition
- **Usage**: Detects up to 2 hands with 21 3D landmarks each
- **Why**: Google's ML solution provides accurate, low-latency hand tracking in the browser
- **Key Metrics**:
  - **Hand Distance**: Measures palm-to-palm distance for expansion effect
  - **Hand Tension**: Calculates fingertip-to-wrist distance to detect fist closure
  - Uses landmarks [0] (wrist), [8, 12, 16, 20] (fingertips), [9] (middle finger base)

### **Camera API (MediaPipe Utilities)**

- **Purpose**: Access device camera stream
- **Usage**: Provides video feed to MediaPipe for hand detection
- **Configuration**: 640×480 resolution, continuous frame processing
- **Constraints**: Requires HTTPS or localhost due to browser security

### **lil-GUI**

- **Purpose**: Minimal debug/control UI
- **Usage**: Runtime color and size adjustment without code changes
- **Why**: Lightweight (19KB), clean modern design, zero dependencies

## 🎨 Visual Features

### Particle System Architecture

```
15,000 particles × 3 states:
├─ Position (2025 text vertices)
├─ Target Position (2026 text vertices)
└─ Random Offset (noise variation)
```

### Shader Effects

1. **Morphing**: Smooth interpolation between two 3D text geometries
2. **Expansion**: Hand distance → radial displacement from center
3. **Compression**: Fist closure → pull toward origin + jitter
4. **Noise**: Simplex noise creates organic floating motion
5. **Alpha Blending**: Additive blending for holographic glow

### Gesture Controls

| Gesture            | Effect                   | Technical Detail                 |
| ------------------ | ------------------------ | -------------------------------- |
| **Hands Apart**    | Particles expand outward | `uExpansion` × 30.0 displacement |
| **Hands Together** | Particles return to text | Smooth lerp interpolation        |
| **Fists Closed**   | Compression + vibration  | Pull to center + sin wave jitter |
| **Hands Open**     | Smooth floating          | Simplex noise animation          |

## 📐 Mathematical Foundations

### Morph Interpolation

```glsl
vec3 basePos = mix(position, position2026, uMorph);
// uMorph: 0.0 = "Bye 2025", 1.0 = "Welcome 2026"
```

### Expansion Algorithm

```glsl
vec3 expansionDir = normalize(basePos);
vec3 expandedPos = basePos + expansionDir * (uExpansion * 30.0 * (aRandom + 0.5));
// Radial displacement scaled by hand distance and per-particle randomness
```

### Tension Effect

```glsl
float tensionEffect = uTension * 5.0 * sin(uTime * 20.0 + aRandom * 10.0);
finalPos = mix(finalPos, vec3(0.0), uTension * 0.5);
// Oscillating jitter + linear interpolation toward center
```

### Simplex Noise

- 3D coherent noise function for smooth organic motion
- Implementation: Modified Stefan Gustavson algorithm
- Period: `basePos * 0.1 + uTime * 0.5`
- Range: [-1, 1] → subtle vertex displacement

## 🛠️ Setup & Requirements

### Browser Requirements

- **Chrome/Edge**: Full support (recommended)
- **Firefox**: Full support
- **Safari**: Requires iOS 14.3+ / macOS 11+
- **Required Features**:
  - WebGL 2.0
  - ES6 Modules (import maps)
  - MediaStream API (camera)
  - SIMD support (for MediaPipe performance)

### Running Locally

#### Option 1: Python HTTP Server

```bash
# Python 3.x
python -m http.server 8000

# Python 2.x
python -m SimpleHTTPServer 8000
```

Open: http://localhost:8000/particles.html

#### Option 2: Node.js HTTP Server

```bash
npx http-server -p 8000
```

#### Option 3: VS Code Live Server

1. Install "Live Server" extension
2. Right-click `particles.html`
3. Select "Open with Live Server"

### Camera Permissions

- **First Visit**: Browser will prompt for camera access
- **Denied**: Fallback message appears with instructions
- **Required**: Must serve over HTTPS or localhost
- **Privacy**: All processing happens locally; no data is transmitted

## ⚙️ Configuration

### Tunable Parameters (via GUI)

| Parameter      | Default | Range   | Effect                         |
| -------------- | ------- | ------- | ------------------------------ |
| Particle Color | #FFD700 | Any hex | Overall particle hue           |
| Particle Size  | 2.5     | 1-10    | Point size (scales with depth) |

### Advanced (in code)

```javascript
const config = {
  particleCount: 15000, // Total particles (GPU limited)
  morphSpeed: 0.005, // Text transition rate
  // Hand smoothing: lerp factor 0.1 in onHandsResults()
};
```

## 🎓 Learning Resources

### Three.js

- [Official Documentation](https://threejs.org/docs/)
- [Examples](https://threejs.org/examples/)
- [Journey Course](https://threejs-journey.com/)

### GLSL Shaders

- [The Book of Shaders](https://thebookofshaders.com/)
- [Shader School](https://github.com/stackgl/shader-school)
- [Three.js Custom Shaders](https://threejs.org/docs/#api/en/materials/ShaderMaterial)

### MediaPipe

- [Hands Solution Guide](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)
- [Web Implementation](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker/web_js)
- [Landmark Index Reference](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker#hand_landmark_model)

### WebGL

- [WebGL Fundamentals](https://webglfundamentals.org/)
- [MDN WebGL Guide](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)

## 🔧 Performance Optimization

### GPU Optimization

- All 15,000 particles animated in parallel on GPU
- `BufferAttribute` for zero-copy geometry data
- Additive blending (`AdditiveBlending`) for transparent overlap
- Depth write disabled (`depthWrite: false`) to avoid sorting overhead

### CPU Optimization

- Hand tracking at 640×480 (not full HD) for faster inference
- Smooth interpolation (lerp factor 0.1) reduces jitter and update frequency
- Minimal DOM manipulation after initialization

### Memory Management

- Static geometry buffers (no per-frame allocation)
- Uniform updates only (no attribute rebinding)
- Reused Three.js objects throughout lifecycle

## 🐛 Troubleshooting

### "Camera access failed"

- **Cause**: Not using HTTPS or localhost
- **Fix**: Use local server (see Setup) or deploy to HTTPS host

### Particles not responding to hands

- **Check**: Is camera feed working? (check browser console)
- **Check**: Adequate lighting for MediaPipe detection
- **Fix**: Wave hands clearly in front of camera

### Low frame rate

- **Reduce**: `particleCount` (try 5000-10000)
- **Reduce**: Camera resolution in `initMediaPipe()` (try 320×240)
- **Check**: GPU drivers up to date

### Text looks blocky

- **Increase**: `curveSegments` in `TextGeometry` (currently 20)
- **Enable**: Higher `devicePixelRatio` if capped at 1

## 📄 License

This is a demonstration project showcasing web technologies. Feel free to learn from and adapt the code for your own projects.

## 🎉 Credits

- **Three.js**: Ricardo Cabello (mrdoob) and contributors
- **MediaPipe**: Google AI team
- **lil-GUI**: Georgi Nikoloff (georgealways)
- **Simplex Noise**: Stefan Gustavson (GLSL implementation)
- **Font**: Helvetiker Bold (Three.js examples)

---

**Built with**: JavaScript ES6 modules, WebGL 2.0, WebAssembly (MediaPipe), and passion for interactive graphics. 🚀
