# Project Atlas: AAA Medical Visualization & VR Surgical Simulation Platform

[![Unity 6](https://img.shields.io/badge/Unity-6000.2.8f1%20LTS-black?style=flat-square&logo=unity)](https://unity.com/)
[![Render Pipeline](https://img.shields.io/badge/Render%20Pipeline-Universal%20RP%20(URP%2017.2.0)-00E5FF?style=flat-square)](https://unity.com/srp/universal-render-pipeline)
[![XR](https://img.shields.io/badge/XR-OpenXR%20%7C%20XR%20Interaction%20Toolkit%203.2-0284C7?style=flat-square)](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.2/manual/index.html)
[![Physics](https://img.shields.io/badge/Physics-SofaUnity%20Soft--Body%20Deformation-FF6B35?style=flat-square)](https://www.sofa-framework.org/)
[![LookDev](https://img.shields.io/badge/LookDev-Blender%205.2%20LTS%20%7C%20Cycles%20AgX-E87D0D?style=flat-square&logo=blender)](https://www.blender.org/)
[![License](https://img.shields.io/badge/License-Proprietary-gray?style=flat-square)](#license)

**Project Atlas** is an experimental 3D medical visualization, anatomical atlas, and virtual reality surgical simulation platform. Combining clinical-grade anatomical accuracy (*Complete Anatomy* / *Visible Body* benchmark) with AAA game look development, real-time soft-tissue biomechanics, and interactive procedural training, the platform bridges didactic anatomical exploration and immersive pre-operative rehearsal.


> Educational Unity research prototype. Anatomical and biomechanical accuracy, procedural training outcomes, and performance claims require independent validation; not intended for clinical decisions or surgical planning.

---

## 🌟 Architectural Highlights

- **Cinematic Startup & Main Menu Command Centre**: Multi-stage initialization with animated ECG pulse-line telemetry (Stage A) transitioning smoothly into a clinical 3-point illumination reveal (Stage B).
- **Interactive 3D Anatomical Viewport**: Central pedestal viewport with real-time orbit controls, inertia damping, distance-clamped zoom, viewport panning, double-click framing reset, and subtle idle turntable motion.
- **Biologically Driven Idle Micro-Motions**: Procedural real-time animations including 72 BPM ventricular contraction curves and rhythmic respiratory chest-wall displacement.
- **Biomechanical Soft-Tissue Physics**: Integrated **SofaUnity** finite-element tissue deformation, cutting, squeezing, and interactive surgical tool interactions.
- **Clinical Telemetry & Context Engine**: Live data-driven inspection feeds displaying clinical objectives, target pathology, procedural risk index, specimen classification, and targeted camera trajectories.
- **Cross-Platform XR & Desktop Architecture**: Seamlessly scales across VR HMDs (Meta Quest 2/3/Pro, HTC Vive, Valve Index via OpenXR) and high-resolution desktop workstations (1080p, 1440p, 4K).

---

## 🔬 Core Medical Modules

The application is structured into six non-negotiable clinical modules, each backed by dedicated PBR materials, custom shaders, and interactive simulation scenes:

```
┌────────────────────────────────────────────────────────────────────────┐
│                         PROJECT ATLAS MODULE SUITE                     │
├────┬─────────────────────────────┬──────────────────────────┬──────────┤
│ ID │ Clinical Module             │ Primary 3D Asset         │ Scene    │
├────┼─────────────────────────────┼──────────────────────────┼──────────┤
│ 01 │ FULL ANATOMY EXPLORER       │ Human_Torso_Anatomy_Full │ Scene 04 │
│ 02 │ CARDIOLOGY SUITE            │ Heart_Detailed           │ heart/04 │
│ 03 │ DENTAL SURGERY              │ Dental_Mandible_Teeth    │ Scene 03 │
│ 04 │ HEPATIC & SOFT TISSUE       │ Digestive_System         │ LiverCut │
│ 05 │ SURGICAL PROCEDURE SUITE    │ Surgical_Instruments_Tray│ Scene 06 │
│ 06 │ VIRTUAL OPERATING THEATRE   │ Operating_Theatre_Suite  │ Scene 08 │
└────┴─────────────────────────────┴──────────────────────────┴──────────┘
```

### Module 01 — Full Anatomy Explorer
- **Target Asset**: `Human_Torso_Anatomy_Full.fbx`
- **Scope**: Comprehensive exploration of muscular, skeletal, nervous, cardiovascular, digestive, respiratory, and urinary organ systems.
- **Interactions**: Subsystem layer toggles (Bone, Muscle, Viscera, Vascular, Neural), cross-sectional cutaways, and focus isolate mode.

### Module 02 — Cardiology Suite
- **Target Asset**: `Heart_Detailed.fbx`
- **Scope**: High-fidelity myocardial surface, coronary arterial/venous trees (LAD, RCA, Circumflex), internal chamber structures (atria, ventricles, bicuspid/tricuspid valves).
- **Mechanics**: 72 BPM dynamic cardiac cycle with systolic/diastolic volume changes and interactive hemodynamic flow paths.

### Module 03 — Dental Surgery
- **Target Asset**: `Dental_Mandible_Teeth.fbx`
- **Scope**: Adult mandibular arc, alveolar ridge, periodontal ligaments, and individual anatomical tooth sockets.
- **Mechanics**: Multi-axis tooth extraction kinematics, dental elevator and forceps interactions, root canal cavity visualization.

### Module 04 — Hepatic & Soft Tissue Surgery
- **Target Asset**: `Digestive_System.fbx` / `VH_M_Liver.glb`
- **Scope**: Liver lobes, gall bladder, biliary ducts, and associated portal vasculature.
- **Mechanics**: Real-time soft-body cutting via SofaUnity, tissue puncture, cauterization resistance, and grasping deformation.

### Module 05 — Surgical Procedure Suite
- **Target Asset**: `Surgical_Instruments_Tray.fbx`
- **Scope**: Sterilized surgical mayo stand featuring scalpel (No. 10/15), Metzenbaum scissors, Kelly hemostatic forceps, tissue pickups, and retractor sets.
- **Mechanics**: Two-handed instrument pickups, haptic resistance feedback, and precision articulation.

### Module 06 — Virtual Operating Theatre
- **Target Asset**: `Operating_Theatre_Suite.fbx`
- **Scope**: Full ISO-standard surgical theatre complete with multi-head surgical luminaires, anesthesia gas workstations, laparoscopic tower displays, and synchronized clinical audio telemetry.

---

## 🛠️ Technology Stack & Architecture

| Domain | Technology / Specification |
| :--- | :--- |
| **Engine** | Unity 6000.2.8f1 LTS |
| **Render Pipeline** | Universal Render Pipeline (URP 17.2.0) with Forward+ Rendering |
| **VR / XR Subsystem** | OpenXR, Unity XR Interaction Toolkit (XRI 3.2.1), XR Hands |
| **Physics Engines** | SofaUnity (FEM Soft Tissue), PhysX 5.x (Rigid Body & Mesh Colliders) |
| **LookDev & 3D DCC** | Blender 5.2.2 LTS (Cycles AgX High Contrast, OpenImageDenoise) |
| **Language & Scripting** | C# (.NET Standard 2.1), Roslyn Analyzers, Unity Asmdef Architecture |
| **UI Framework** | Unity UI (UGUI), TextMeshPro with LiberationSans SDF typography tokens |

### Script Architecture Overview

```
Assets/MedicalSimulation/Scripts/
├── Anatomy/
│   ├── AnatomyCameraController.cs       # Viewport orbit, framing, and bounds fitting
│   └── AnatomyModelController.cs        # Organ hierarchy, visibility, and layer filtering
├── Core/
│   ├── BootstrapController.cs           # System cold-start, hardware & memory auditor
│   ├── MedicalAppManager.cs             # Global state machine & persistence singleton
│   └── LevelStoryController.cs          # Campaign progression coordinator
├── MainMenu/
│   ├── MainMenuController.cs            # Master orchestrator & canvas binding
│   ├── ModuleAssetRegistry.cs           # Data-driven 6-module metadata catalog
│   ├── ModelPresentationController.cs   # Circular pedestal & 3-point clinical lighting rig
│   ├── ModelRotationController.cs       # Mouse orbit, inertia damping & scroll zoom
│   ├── ModulePreviewController.cs       # Model bounds fitting & physiological idle motion
│   ├── ModuleNavigationController.cs    # 6-module UI list, active cyan state & telemetry
│   ├── StartupSequenceController.cs     # Stage A ECG trace & Stage B lighting reveal
│   └── SceneTransitionController.cs     # Async cinematic cross-fader
├── OperatingTheatre/
│   ├── OperatingTheatreController.cs    # Room environmental control & equipment states
│   ├── ClinicalMonitorController.cs     # Live patient vitals & ECG waveforms
│   └── MedicalAudioController.cs        # Multi-channel ambient spatial audio
└── UI/
    ├── MedicalWorkstationUIController.cs# Clinical sidebar & telemetry HUD
    └── Medical3DComponentViewer.cs      # Interactive component isolation viewer
```

---

## 🚀 Getting Started

### Prerequisites

- **Unity Hub**: Version 3.8.0 or newer.
- **Unity Editor**: `6000.2.8f1` (Unity 6 LTS) with Universal Render Pipeline and Windows Build Support.
- **Hardware**:
  - **GPU**: NVIDIA GeForce RTX 3060 / AMD Radeon RX 6700 XT or higher (Vulkan / DirectX 12).
  - **RAM**: 16 GB minimum (32 GB recommended for 4K texture streaming).
  - **Storage**: 15 GB free SSD space.
- **VR Headset (Optional for XR Mode)**:
  - Meta Quest 2 / 3 / Pro (via Quest Link or AirLink)
  - Valve Index / HTC Vive (via SteamVR / OpenXR runtime)

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/praveeneyyy/arvr.git
   cd arvr
   ```

2. **Open in Unity Hub**
   - Launch **Unity Hub**.
   - Click **Add** → **Add project from disk**.
   - Select the cloned project root folder (`arvr`).
   - Confirm editor version `6000.2.8f1`.

3. **Verify Build Settings & Scene Indexing**
   Navigate to `File > Build Settings...` and confirm the scenes are indexed in exact sequence:
   - `00_Bootstrap` (Index 0)
   - `01_MainMenu` (Index 1)
   - `02_StoryIntro` (Index 2)
   - `03_DentalClinic` (Index 3)
   - `04_AnatomyLab` (Index 4)
   - `05_DiagnosisLab` (Index 5)
   - `06_ProcedureLab` (Index 6)
   - `07_FinalAssessment` (Index 7)
   - `08_VirtualOperatingTheatre` (Index 8)

4. **Run the Application**
   - Open [`Assets/Scenes/00_Bootstrap.unity`](Assets/Scenes/00_Bootstrap.unity) in the Editor.
   - Press **Play**.
   - Experience the Stage A ECG telemetry initialization, followed by the Stage B clinical reveal into the interactive 3D Main Menu.

---

## 🎮 Navigation & Interaction Controls

### Desktop (Mouse & Keyboard)

| Action | Input Binding | Description |
| :--- | :--- | :--- |
| **Orbit Model** | Left Click + Drag | Smooth spherical rotation with realistic inertia damping |
| **Zoom Viewport** | Mouse Scroll Wheel | Continuous focal zoom clamped between `1.2m` and `5.5m` |
| **Pan Viewport** | Right Click + Drag | Fine Cartesian translation across the viewing plane |
| **Reset View** | Double Left-Click | Smoothly interpolates camera back to original pedestal framing |
| **Skip Startup** | `Space` / `Escape` | Immediately completes Stage A/B sequence and activates UI |
| **Module Select** | Click Module Tab | Switches active 3D model, adjusts lighting & updates telemetry |
| **Launch Module**| Click `ENTER SUITE` | Executes smooth cinematic fade into the selected simulation |

### Virtual Reality (OpenXR Controllers)

| Action | Controller Binding |
| :--- | :--- |
| **Primary Laser Interaction** | Trigger Button (Index Finger) |
| **Grip / Tool Manipulation** | Grip Button (Hand Squeeze) |
| **Spatial Teleportation** | Forward Thumbstick (Ray Teleport Arc) |
| **HUD / Quick Menu** | Menu Button (Left Controller) |

---

## 🎨 Blender LookDev & Asset Pipeline

The project includes custom Blender automation scripts and studio presentation `.blend` files configured for Cycles Path Tracing LookDev:

- **Presentation Studio Blend**: `Assets/MedicalSimulation/BlenderModels/ProjectAtlas_Presentation_Studio.blend`
- **Render Output**: Photorealistic reference renders using AgX High Contrast color management and OpenImageDenoise.
- **Headless Build Automation**: Automated Blender scripts located in `BlenderAutomation/` allow rebuilding, normal recalculation, UV optimization, and FBX export directly from the command line:
  ```powershell
  # Launch automated validation and build pipeline
  python BlenderAutomation/build_project_atlas.py
  ```

---

## 📁 Repository Structure

```
arvr/
├── Assets/
│   ├── Art/                            # Core textures, environment HDRs, and materials
│   ├── MedicalSimulation/
│   │   ├── Art/                        # Anatomical FBX models, PBR textures, renders
│   │   ├── BlenderModels/              # Master .blend files and presentation studios
│   │   ├── Materials/                  # Custom URP PBR clinical materials
│   │   ├── Prefabs/                    # Configured organ and character prefabs
│   │   ├── Resources/                  # Runtime models, audio clips, and thumbnails
│   │   └── Scripts/                    # C# clinical simulation and UI subsystems
│   ├── Plugins/
│   │   └── SofaUnity/                  # Sofa soft-body simulation native libraries
│   ├── Samples/                        # XR Interaction Toolkit starter packages
│   ├── Scenes/                         # Ordered clinical simulation scenes (00 - 08)
│   └── XR/                             # OpenXR and controller mapping settings
├── BlenderAutomation/                  # Python batch build, audit, and LookDev scripts
├── Packages/                           # Unity package manifest (URP, XRI, SofaUnity)
├── ProjectSettings/                    # Engine, input, tags, and build configurations
└── README.md                           # Master project documentation
```

---

## 👨‍💻 Author & Contributions

- **Repository**: [praveeneyyy/arvr](https://github.com/praveeneyyy/arvr)
- **Developer**: Praveen ([@praveeneyyy](https://github.com/praveeneyyy))
- **Email**: [praveensky2006@gmail.com](mailto:praveensky2006@gmail.com)

---

## 📄 License

This repository and all associated anatomical assets, custom shaders, and simulation code are developed for advanced educational, clinical simulation, and research purposes. All rights reserved.


## Maintenance

Open the repository root in the Unity editor version recorded in `ProjectSettings/ProjectVersion.txt`. Preserve `Assets/`, `Packages/` and `ProjectSettings/`; consult `ASSET_MANIFEST.md` for asset provenance. Test XR and non-XR builds separately on target hardware. This is a native Unity project, not a Vercel/Render web service.
