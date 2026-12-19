# Hardware Hackathon 4.0 — Submission Checklist

**Project:** PS02 – Intelligent Inventory and Material Traceability System for Factories using ESP32-S3  
**Repository:** `syashwanth1202-glitch/Hardware_Hackathon4.0_Intelligent_Inventory`  
**Event:** Hardware Hackathon 4.0 (PCB Cupid × LionCircuits)

> Status legend: `[x]` Uploaded & verified | `[~]` Partially uploaded / in progress | `[ ]` Pending

---

## Core Submission Deliverables

- [~] **Project Description & Documentation (`README.md`)**
  - Existing title and problem statement (`PS02`) preserved.
  - Added development-ordered image sections: Breadboard Prototype and Development, PCB Layout and Design, Physical PCB Fabrication, and Fusion 360 3D CAD Design.
  - FirmGen demonstration video link preserved (`./Demo/FirmGen_Demo.mp4`).
  - Full project overview, architecture, setup instructions, BOM, and usage docs still pending.
- [ ] **Complete Demo Video (1–2 minutes, FirmGen + Working Hardware)**
  - **NOT fulfilled yet.** Only FirmGen demonstration evidence is uploaded; confirmation that it demonstrates both FirmGen and working hardware is pending.
- [x] **FirmGen Demonstration Video Evidence (`Demo/FirmGen_Demo.mp4`)**
  - Format: MP4 (`854 × 480`, video + audio), duration: `60.634 s` (`00:01:00`), size: `18,094,319` bytes (`18.10 MB` decimal / `17.26 MiB`).
  - GPS (`©xyz`) and device/camera (`meta`, `uuid`) metadata stripped losslessly from the copy; original file untouched.
  - Visual/audio review approved by user; uploaded and verified on GitHub (`f3aef38`, HTTP `200`, `18,094,319` bytes).
- [ ] **PCB Design Source Files, Schematics & Fabrication Outputs**
  - Visual reference uploaded: `Images/KiCad_PCB_Layout.png` (screenshot only).
  - [ ] Actual KiCad source project & schematic files (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`)
  - [ ] Gerber / drill / fabrication files
  - *Note:* Existing local unstaged deletion of `pcb design (1).zip` is left untouched per user instructions.
- [ ] **3D CAD Source Files (Fusion 360 / STEP)**
  - Visual references uploaded: `Images/Fusion_360_Model_View_1.jpeg` and `Images/Fusion_360_Model_View_2.jpeg` (renders/screenshots only).
  - [ ] Actual STEP / Fusion 360 CAD source files
- [ ] **Images & Visual Documentation**
  - [ ] **Hardware & Build Progress Photos — 3 of minimum 4 required photos uploaded (pending 1+ more photo)**
    - [x] `Images/Breadboard_Working_Prototype.jpeg` (powered working breadboard prototype)
    - [x] `Images/Physical_PCB_Front.jpg` (fabricated bare PCB front side — EXIF/GPS stripped)
    - [x] `Images/Physical_PCB_Back.jpg` (fabricated bare PCB back side — EXIF/GPS stripped)
  - [x] PCB design layout screenshot (`Images/KiCad_PCB_Layout.png` — visual reference only)
  - [x] 3D CAD enclosure renders (`Images/Fusion_360_Model_View_1.jpeg`, `Images/Fusion_360_Model_View_2.jpeg` — visual references only)
  - [ ] Team group photo
  - [ ] FirmGen screenshots
- [ ] **Source Code & Firmware**
  - ESP32-S3 firmware source code (including FirmGen-generated/integrated code) and supporting software pending.
- [ ] **Presentation Slides**
  - Final pitch / presentation deck pending.
- [ ] **Working Physical Prototype (Live Demonstration)**
  - Ready for live judging demonstration.

---

## Pre-Upload Safety & Compliance Checks

- [x] Original source files preserved unmodified (video + all 6 images)
- [x] GPS & unnecessary device metadata removed from `Demo/FirmGen_Demo.mp4`
- [x] GPS, EXIF, and device metadata removed from `Images/Physical_PCB_Front.jpg` and `Images/Physical_PCB_Back.jpg` (Display P3 ICC color profile preserved; pixel data lossless)
- [x] Remaining 4 images verified free of GPS/EXIF/device metadata (`Breadboard_Working_Prototype.jpeg`, `KiCad_PCB_Layout.png`, `Fusion_360_Model_View_1.jpeg`, `Fusion_360_Model_View_2.jpeg`)
- [x] Duplicate image check passed (all 6 images have unique hashes, dimensions, and sizes)
- [x] Visual sensitive-info check completed (no passwords, keys, emails, phone numbers, faces, or ID badges)
- [x] User visual/audio review confirming no exposed credentials, API keys, Wi-Fi passwords, tokens, or private info in `Demo/FirmGen_Demo.mp4`
- [ ] Originality confirmed (project built on-site during hackathon hours; no plagiarized/pre-built code)
- [ ] Open-source license / public GitHub sharing review (code, schematics, and presentation materials may be published publicly by organizers)

---

## Git & Repository Hygiene

- [x] Connected to existing GitHub repository (`origin/main`)
- [x] Unrelated local deletion (`pcb design (1).zip`) left unstaged and untouched
- [x] FirmGen demonstration video committed (`f3aef38`) and verified on GitHub (`HTTP 200`, `18,094,319` bytes)
- [x] Six project images (`Images/`), `README.md`, and `SUBMISSION_CHECKLIST.md` committed (`"Add prototype, PCB fabrication and Fusion 360 design images"`, `540751a`) and verified on GitHub (all 6 images + all 7 README links returned `HTTP 200` with exact byte lengths)
