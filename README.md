# Hospital AR Surgery Game

An interactive, browser-based educational game that combines a low-poly 3D operating room with a biomedical engineering portfolio. Built as a single-page HTML experience with Three.js.

## Features

- Four short levels with drag-and-drop and touchscreen interaction
- Holographic instruments and organ-placement activities
- Incision-tracing challenge
- Educational facts about organs and sensor technologies
- Interactive biomedical engineering portfolio
- Recruiter-friendly auto-pilot mode
- Optional WebXR/Scene Viewer/Quick Look augmented-reality export
- Responsive mouse, touch, and reduced-motion support
- No external asset download required for the built-in low-poly models

## Game Flow

1. **Prepare the room** - Place instruments and equipment on the highlighted stations.
2. **Place the organs** - Match organs to their positions and learn about associated sensors.
3. **Trace the incision** - Follow the dotted line along the surgical simulation.
4. **Explore the portfolio** - Interact with the displayed devices to view profile, research, and training details.

The game is purely educational. It contains no blood, real patients, clinical procedures, or medical advice.

## Controls

| Action | Mouse | Touch |
| --- | --- | --- |
| Drag an item | Left-button drag | Finger drag |
| Rotate the camera | Drag the scene | Drag with one finger |
| Zoom | Mouse wheel | Pinch with two fingers |
| Interact with portfolio items | Click | Tap |

Use the **AR** button to attempt to open the generated 3D scene in a compatible device AR viewer.

## Run Locally

The project is a single static file and only requires a local HTTP server.

```bash
git clone https://github.com/SimonGrQ/AR_game_Try.git
cd AR_game_Try
python3 -m http.server 8000
```

Open `http://localhost:8000` in a modern browser.

## Deploy on GitHub Pages

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save and wait for the Pages deployment.

GitHub Pages serves the project over HTTPS, which is required for most browser AR features.

## AR Support

The AR button dynamically loads the required Three.js exporter and Google `<model-viewer>` libraries.

AR support varies by browser and device:

- Android: Chrome with ARCore-supported hardware and WebXR/Scene Viewer support
- iPhone/iPad: Safari with Quick Look support
- Desktop: AR is generally unavailable

The page must also be served over HTTPS. If AR is unavailable, the 3D experience remains usable in the browser.

## Technologies

- HTML5, CSS, and vanilla JavaScript
- [Three.js r128](https://threejs.org/)
- Three.js GLTFLoader
- Three.js GLTFExporter
- [Google model-viewer](https://modelviewer.dev/)
- WebGL

## External Services

The project loads Three.js and model-viewer resources from CDNs at runtime. An internet connection is therefore required unless those scripts are vendored locally.

Optional GLB models can be registered in the `MODELS` object near the top of `index.html`. The built-in low-poly fallback geometry is used when a URL is empty or unavailable.

## Author

**Simón Grajal**

- Biomedical Engineer
- MedTech R&D
- Instrumentation and sensors
- Signal processing

- Email: [simonvld18@gmail.com](mailto:simonvld18@gmail.com)
- LinkedIn: [Simón Grajal Quintero](https://www.linkedin.com/in/sim%C3%B3n-grajal-quintero)

## License

No license has been specified for this repository. Please contact the author before reusing or redistributing substantial portions of the project.
