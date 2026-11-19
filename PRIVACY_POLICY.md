# Privacy Policy for StudyMation

**Effective Date:** November 19, 2026

**StudyMation** is a Chrome browser extension designed for animators, storyboarders, and choreographers that provides a frame-by-frame playback HUD, segment looping, horizontal video mirroring, speed controls, and a composition grid overlay on YouTube videos.

---

## 1. Data Collection and Usage
StudyMation **does not collect, store, process, share, or transmit any personal data, browsing activity, or user information**.

* **No Personal Information:** We do not collect names, email addresses, account credentials, IP addresses, or personal identifiers.
* **No Browsing or Watch History:** While StudyMation runs on `https://www.youtube.com/*` to attach playback controls and visual overlays to the video player, all operations occur locally in real time within your active browser tab's memory. Neither your watch history nor the videos you study are ever logged, stored, or transmitted anywhere.
* **No Analytics or Tracking:** StudyMation contains no third-party analytics, telemetry, advertising scripts, cookies, or trackers.
* **No External Network Requests:** The extension operates 100% locally on your device. Even its custom interface font (`Ubuntu-Medium.ttf`) is bundled directly inside the extension package so that no external font servers are contacted.

---

## 2. Permissions Justification
StudyMation requests the minimum permissions necessary to function:

* **Host Permission (`https://www.youtube.com/*`):** Required solely to inject the local StudyMation playback HUD (`content.js`), stylesheet (`style/style.css`), and bundled local font (`fonts/Ubuntu-Medium.ttf`) onto YouTube watch pages so the extension can interact with the page's HTML5 `<video>` element (for frame-by-frame seeking, A–B segment looping, playback speed adjustments, horizontal CSS mirroring, and displaying the rule-of-thirds grid overlay).

---

## 3. Data Sharing and Transfers
Because StudyMation does not collect any user data:
* We do **not** sell, trade, or transfer user data to third parties.
* We do **not** use or transfer user data for purposes unrelated to the extension's single purpose.
* We do **not** use or transfer user data to determine creditworthiness or for lending purposes.

---

## 4. Changes to This Privacy Policy
If future updates to StudyMation introduce features that affect how data is handled (for example, using browser storage to save user HUD preferences locally), this Privacy Policy will be updated accordingly with a revised effective date.

---

## 5. Contact
If you have any questions or concerns about this Privacy Policy or StudyMation's privacy practices, please open an issue on our official GitHub repository:
* https://github.com/Chemist3-Lab/StudyMation/issues
