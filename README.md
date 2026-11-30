# Book of Mormon: The Living Journey

**A 3D browser adventure inspired by stories and teachings from the Book of Mormon.**

**Project status:** Version 1.0 Beta — an educational, fan-made prototype. Some missions reuse environments and gameplay systems; the campaign has not been fully tested across all devices.

## 🎮 Play

Visit **https://newzone16.github.io/book-of-mormon-living-journey/** once GitHub Pages is enabled. The game runs in a modern browser with WebGL support. An internet connection is needed for externally loaded libraries.

## 🗺️ Features

- Expanded campaign of 18 story-inspired missions, with mission selection and completion tracking
- 3D exploration with first- and third-person camera views
- Interactive NPC dialogue, houses, and doors
- Sword combat, opponents, and player health
- Shipbuilding, sailing, and ocean waves
- Wildlife, day/night transitions, changing weather, original generated music, and sound effects
- Keyboard, gamepad, and touchscreen controls
- Adjustable graphics quality for performance
- Local autosave to help continue from the last session

**Saving:** Progress is stored locally in the browser on the same device. It does not sync between devices and can be lost if the player clears site data or uses private browsing. New versions of the game may change save compatibility.

## 💻 Built with

- **HTML5:** page and game interface
- **CSS3:** layout, menus, and responsive styling
- **JavaScript:** gameplay, characters, mission logic, combat, and saving
- **Three.js / WebGL:** real-time 3D graphics
- **Web Audio API:** generated music and sound effects
- **Web Speech API:** optional dialogue speech
- **LocalStorage:** device-based game progress

This is an independent, AI-assisted game development project, developed iteratively with gameplay fixes and optimization.

## 🚀 Hosting on GitHub Pages

This repository keeps the main game in `index.html`. To publish it:

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main`, folder `/ (root)`, then **Save**.
4. GitHub will publish the game at the URL above when deployment completes.

## 🕹️ Basic controls

| Action | PC control |
| --- | --- |
| Move | W / A / S / D |
| Look around | Mouse |
| Interact | E |
| Sword attack | F / left mouse click (Combat Fix versions) |
| Change camera | C |
| Run | Shift |
| Pause | Esc |

The published Expanded Edition may use slightly different controls; refer to its in-game instructions.

## 📖 Disclaimer

This is an independent, unofficial educational fan project. It is **not affiliated with, sponsored by, or endorsed by The Church of Jesus Christ of Latter-day Saints**. Certain quests and character interactions are creative adaptations rather than exact reproductions of scripture.

## Feedback

If you find a bug, please open an Issue in this repository and describe your browser, device, and how to reproduce it.
