# BLACKBOARD

**Your creative workspace.**

A lightweight, offline-first visual workspace for collecting ideas, reference images, writing, sketching and planning creative projects. Built as a standalone HTML application with a minimalist, customizable Liquid Glass interface.

[Launch online](https://obliu.github.io/blackboard/) · [Download HTML](https://obliu.github.io/blackboard/download.html) · [Raw standalone file](https://raw.githubusercontent.com/obliu/blackboard/main/blackboard-alpha.html)

## Features

- Freeform canvas with mouse-wheel zoom, pan, object selection and resizing.
- Paste screenshots and images directly from the clipboard, or import and drag and drop images and videos. Video codec support depends on the browser.
- Editable text with fonts, size, colour, bold, italic and hyperlinks.
- Chalk and pen drawing tools, eraser, undo/redo and multi-object selection.
- Projects and folders with drag-and-drop organisation, duplication, favourites, search, preview cards, sorting and bulk management.
- 20 built-in creative templates and personal templates, with preview, editable template drafts, import, export, merge and reset.
- Editable tables, checklists and tabs, auto-layout and Shift alignment; guide lines are optional and off by default.
- Local project storage, project export, workspace backup and import; cross-tab change and conflict handling.
- Black, Grey and Light themes; Classic, Lens and Glass interface styles.
- Dynamic reflections during canvas navigation, adjustable blur, custom cursors, colour selectors and adaptive dropdown text.
- Optional favourite star/heart pulse (on by default), compact mobile Home and responsive controls.
- Toolbar placement on any of the four sides, with Top as the default; optional hover overflow menu and canvas minimap (off by default).
- Audio import and playback, plus a project trash with restore and permanent deletion.
- Optional elastic interface motion in supported non-Classic styles, plus independent Menu and Workflow elastic motion, plus Off, Smooth and Liquid tool-switch modes.
- Optional interactive Alien mode with animated stars and a passing UFO.

- Infinite canvas by default, optional bounded canvas with free camera navigation, configurable zoom limits and optional FPS display.
- Floor plan tools, geometric forms, arrows, rotation and Shift angle snapping.
- Classic provides a simplified interface without Liquid Glass animations.

- Improved clipboard import, with multiline text handling and a success notification after media is imported.
- Double-click an image in Select mode to replace it, retaining its position, size, rotation and grouping.

## Star Atlas

- Separate project galaxies, project-local solar systems and canvas star maps with independent navigation.
- Canvas elements can be grouped into a star with a chosen orbit, colour and celestial type.
- Four menu appearances: animated stars, galaxies, animated 3D galaxies, and animated 3D black holes.
- Customizable nebula brightness, RGB cycling, performance presets, independent map zoom and optional WASD/mouse-look flight (galaxy and system views only).
- Automatic insertion focus is optional and disabled by default.
- Central-body and orbital styles, independent menu backgrounds, a Discoveries catalogue with live previews, and advanced 3D volumetric star distribution and glow controls.
- Fly Mode magnetic targeting: WASD, mouse look, Shift turbo, centered left click or hold to select, and right click or Q to deselect. Normal-mode selection is independent.
- Discoveries with per-object previews, rename, orbit editing, favourites, and separate galaxy display-size controls.
- Star Atlas Projects and Templates card galleries with full-card navigation, gear menus, filters, and custom scrolling.
- In-app hold-to-confirm actions, local activity log, and live browser connectivity status.
- Galaxy-coloured Discoveries icons, orbit-body hover and selected outlines, relative discovery dates, and a Discoveries-only hide-body option.
- Faster, more stable project/template previews, non-disruptive dialogs and menus, refined launcher artwork and template planets.
- Star Atlas includes independently scoped map previews, a points-only canvas map option, camera markers enabled by default in Menu and Projects, organized settings, a separate 14 px interface blur default, and interface sounds off by default.
- Star Atlas performance defaults: Ultra, 144 FPS frame limit, 100% render resolution and automatic quality adjustment off. Actual frame rate depends on the display, browser and hardware.
- Optional continuous 360° rotation for all three Galactic Maps, with context-specific direction and animated previews. RGB speed and audio settings are hidden when their parent feature is off.
- Options parallax pauses during slider adjustments, dropdown interactions and reset confirmation; the Options deck stays visible behind reset dialogs.
- Star Atlas has its own settings reset, distinct galaxy-opening and project/canvas transitions, and direct Options access from both galaxy gears. Galaxy scale responds to WASD camera approach without selection.
- Star Atlas wheel navigation and camera updates have been refined for smoother zoom, with optional FPS display off by default and consistent logo alignment across views.
- Latest procedural visuals and GPU effects are experimental; 

## Alpha Test 289 — latest updates

- New collapsible Performance section, containing the existing preset selector and the three optional canvas optimizations.
- Viewport image renderer (Auto), Fast canvas UI (Auto), and Smart image memory (Auto) are off by default. Explicitly enabled preferences remain opt-in; Reset all settings returns them to off.
- Includes incremental workspace records, binary media deduplication, staged project opening, image quality controls with original-image download, viewport culling, and improved performance diagnostics.
- New creative tools include Sector cards, Smoker layers with reasons/votes, and first-project setup preferences.
- JavaScript syntax and focused simulated regression checks passed. Actual browser FPS and mobile visuals still require real-device validation.

## Alpha Test 263

- Desktop canvas motion uses the native, sharp rendering path for drag, wheel zoom and the zoom slider, targeting up to 144 FPS on supported hardware. The optional FPS counter reports measured frame cadence; actual FPS varies by browser, display and device.
- Star Atlas mobile features a compact toolbar, Audio and Pan in More Tools, non-overlapping minimaps, top-right galaxy controls, and two-finger pinch zoom on the galaxy views and minimaps.
- iOS Home Screen metadata and safe-area handling, with transparent monochrome Blackboard icons and light/dark variants. The operating system controls final Home Screen icon presentation.
- Switching into Star Atlas returns to the homepage and replays the configured startup intro. Mobile cinematic rendering uses a higher-resolution Retina path and an aspect-preserving, brighter chromatic nebula.
- Focused JavaScript, camera and touch-gesture checks passed; physical iPhone rendering and real-device frame rates remain to be verified.

## Getting started

Save `blackboard-alpha.html` and open it in a modern desktop browser. No installation or build step is required. Developer and animation previews are integrated into Settings: Radar backup animation under Intro, and notification preview under Star Atlas → Interface & controls → Notifications. The payment simulation is hidden. 

Open the default Your blackboard project, create a project from Home, choose a template, or open a saved project file. Black is the default theme. Paste images with Ctrl+V, add text or draw directly on the board.

## Highlights

- Layout opens by default; all other settings categories, nested sections and dropdown menus start closed.
- Optional hardware acceleration and interface sounds.
- Save the board as an image, import images and supported videos, and customize reflection colours and motion.
- This development build is not yet fully validated; JavaScript syntax and focused logic checks passed, with full browser/mobile regression testing pending.

## Controls

| Action | Control |
|---|---|
| Zoom | Mouse wheel or zoom slider |
| Align while dragging | Hold Shift (guide lines optional) |
| Reset view | Double-click zoom slider |
| Pan | Drag empty canvas or use Pan |
| Multi-select | Right-click and drag in Select mode |
| Paste | Ctrl+V |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |
| Save project | Ctrl+S |
| Delete selection | Delete |
| Return to Select | Esc |

Keyboard shortcuts can be customized in Settings.

## Data and compatibility

Projects are stored locally in the browser. Export important projects and workspace backups before clearing browser data or switching browsers. Local-file storage behavior can vary between browsers. WebGL optical effects depend on browser and GPU support. DIN Condensed requires a locally available font.

## Development status

Current public build: **Alpha Test 289 (v0.289)**. Visual effects and interaction compatibility remain under testing.

## Public distribution

Free to use, with no installation or account required. The public HTML bundle is compressed and encrypted; the original development source is not distributed. Browser-side decoding does not prevent reverse engineering.

## Credits

BLACKBOARD by OBLIU © 2026.