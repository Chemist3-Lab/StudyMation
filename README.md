<!-- Title + One line description -->
# <img src="icons/icon48.png" width="38" alt="StudyMation Icon" align="top" /> StudyMation
### Frame-by-frame study suited for 2D/3D Animators, storyboarders, and choreographers

---

<!-- Introduction Paragraph -->
## Description
StudyMation is a browser extension and precision playback overlay for YouTube designed to enhance the video analysis experience when studying choreography, action scenes, and animation references.

---

<!-- Features created for users -->
## Features
- **Dynamic Timeline Scrubber:** Automatically bounds to the active Start-End loop points.
- **Precision Frame Skipping:** Skip forward or backward by ±1 frame or jump by ±5 frames.
- **Relative and Absolute Frame Counter:** Displays live frame numbers currently played, or counts relative cycle progress according to the active loops.
- **Start-End Range Looper:** Continuously loops a selected segment until it is cleared.
- **Horizontal Video Flip:** Flips the video on the X-axis with the use of `Mirror` to evaluate composition balance and silhouettes.
- **Rule of Thirds Grid Overlay:** Injects a 3x3 compositional grid for analyzing framing and staging.
- **Variable Playback Speeds:** Switch between `0.25x`, `0.5x`, `1.0x` with smooth active transitions. 

---

<!-- Recommendations -->
## Recommendations
- **Draggable Positioning (Planned):** Allow repositioning of the HUD anywhere on the video player.
- **Collapsible to Mini-Mode (In-Progress):** Provides a compact toggle to minimize the HUD into a slim frame counter for a clearer view; only collapsible was placed.
- **Dynamic Frame Rate Reading (On Hold):** Automatic FPS detection from YouTube is difficult to implement reliably (playback/stream FPS can remain locked or capped at `30fps` depending on environment/stream behavior) and is currently put on hold in favor of the fixed `24fps` rate.

---

<!-- Programming Languages used -->
## Tech Stack
- **JavaScript** — Pure Vanilla DOM manipulation and Media APIs
- **CSS** — Design for the HUD
- **Manifest V3** — Modern Chrome Extension Standard

---

<!-- Directory -->
## Project Structure
```
StudyMation/
├── fonts/                                      
    ├── Ubuntu-Medium.ttf                       # Bundled local font
    └── UFL.txt                                 # Font's License
├── icons/                                      # Extension icons (16, 32, 48, 128px)
    ├── icon16.png
    ├── icon32.png
    ├── icon48.png
    └── icon128.png
├── style/
    └── style.css                               # Custom CSS Styling
├── content.js                                  # Core StudyMation engine & event listeners
├── LICENSE
├── manifest.json                               # Manifest V3 extension configuration
└── README.md                                   # This file (Documentation)
```

---

<!-- Shortcut changes -->
## Keyboard Shortcut changes
### Extension Shortcuts Added
| Key | Action |
| :--- | :--- |
| **`[`** | Set Loop Start (In) |
| **`]`** | Set Loop End (Out) |
| **`Escape`** | Clears Active Loop (when a loop is set) |
| **`M` / `m`** | Toggle Mirror (Flip X) |
| **`G` / `g`** | Toggle Grid Overlay |
| **`-`** | Decrease Playback Speed |
| **`=`** | Increase Playback Speed |
| **`,` / `.`** | Skip -1 / +1 Frame |
| **`<` / `>`** | Jump -5 / +5 Frames |

### Native YouTube Keys Overridden
* **`M`** — Replaced native mute with **Toggle Mirror**
* **`<` / `>`** — Replaced Native speed menu with **±5 Frame Jumps**
* **`,` / `.`** — Replaced native 1-frame seek with **Custom Frame Skipping** 

---

<!-- Installation via Local Setup -->
## Local Installation & Setup
You can install and use this extension locally on any chromium-based browser (Google Chrome, Brave, Microsoft Edge, Opera, Vivaldi):
1. **Clone the repository:**
``` bash
git clone https://github.com/Chemist3-Lab/StudyMation.git
```
2. Open extensions page:
Open your browser and navigate to:
- Chrome / Brave / Opera: ```chrome://extensions/``` 
- Edge: ```edge://extensions/```

3. Enable the **Developer mode** (toggle in the top-right corner).

4. Click the **Load Unpacked** (top-left corner). 
5. Select the cloned ```StudyMation``` folder (containing ```manifest.json```).
6. **Start studying!**
Navigate to any video on YouTube—the StudyMation HUD will automatically appear over the player!

---

<!-- License Information -->
## License
- **Code:** Distributed under the [MIT License](LICENSE).
- **Font:** Bundled `Ubuntu-Medium.ttf` is licensed under the [Ubuntu Font Licence 1.0](fonts/UFL.txt).

---


<!-- Demonstration video or gif -->
## Demonstration
https://github.com/user-attachments/assets/cf3c46f6-9bea-45ca-8dc0-53a3ae2e310a
