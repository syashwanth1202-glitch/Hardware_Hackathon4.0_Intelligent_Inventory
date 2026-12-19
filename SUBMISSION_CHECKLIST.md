# Hardware Hackathon 4.0 — Submission Checklist

**Project:** PS02 – Intelligent Inventory and Material Traceability System for Factories using ESP32-S3  
**Repository:** `syashwanth1202-glitch/Hardware_Hackathon4.0_Intelligent_Inventory`  
**Event:** Hardware Hackathon 4.0 (PCB Cupid × LionCircuits)

> Status legend: `[x]` Uploaded & verified | `[~]` Staged locally (awaiting review/approval) | `[ ]` Pending

---

## Core Submission Deliverables

- [~] **Project Description & Documentation (`README.md`)**
  - Existing title and problem statement (`PS02`) preserved.
  - FirmGen demonstration link added (`./Demo/FirmGen_Demo.mp4`).
  - Full project overview, architecture, setup instructions, BOM, and usage docs still pending.
- [ ] **Complete Demo Video (1–2 minutes, FirmGen + Working Hardware)**
  - **NOT fulfilled yet.** Only FirmGen demonstration evidence is staged locally; confirmation that it demonstrates both FirmGen and working hardware is pending.
- [x] **FirmGen Demonstration Video Evidence (`Demo/FirmGen_Demo.mp4`)**
  - Format: MP4 (`854 × 480`, video + audio), duration: `60.634 s` (`00:01:00`), size: `18,094,319` bytes (`18.10 MB` decimal / `17.26 MiB`).
  - GPS (`©xyz`) and device/camera (`meta`, `uuid`) metadata stripped losslessly from the copy; original file untouched.
  - Visual/audio review approved by user; uploaded and verified on GitHub (`f3aef38`, HTTP `200`, `18,094,319` bytes).
- [ ] **PCB Design Files & Schematics**
  - Design files, schematics, Gerber/fabrication outputs, and PCB renders/images pending.
  - *Note:* Existing local unstaged deletion of `pcb design (1).zip` is left untouched per user instructions.
- [ ] **Images & Visual Documentation**
  - [ ] PCB design images / renders
  - [ ] Hardware / prototype photos
  - [ ] Build progress photos
  - [ ] Team photos
  - [ ] FirmGen screenshots
- [ ] **Source Code & Firmware**
  - ESP32-S3 firmware source code (including FirmGen-generated/integrated code) and supporting software pending.
- [ ] **Presentation Slides**
  - Final pitch / presentation deck pending.
- [ ] **Working Physical Prototype (Live Demonstration)**
  - Ready for live judging demonstration.

---

## Pre-Upload Safety & Compliance Checks

- [x] Original source video preserved unmodified
- [x] GPS location coordinates removed from `Demo/FirmGen_Demo.mp4`
- [x] Unnecessary device/camera metadata (`iQOO 13`, Android version, Vivo camera info) removed from `Demo/FirmGen_Demo.mp4`
- [x] Audio/video payload verified bit-for-bit identical (`mdat` SHA-256 unchanged) and duration preserved (`60.634 s`)
- [x] User visual/audio review confirming no exposed credentials, API keys, Wi-Fi passwords, tokens, or private info in `Demo/FirmGen_Demo.mp4`
- [ ] Originality confirmed (project built on-site during hackathon hours; no plagiarized/pre-built code)
- [ ] Open-source license / public GitHub sharing review (code, schematics, and presentation materials may be published publicly by organizers)

---

## Git & Repository Hygiene

- [x] Connected to existing GitHub repository (`origin/main`)
- [x] Unrelated local deletion (`pcb design (1).zip`) left unstaged and untouched
- [x] Approved files staged, committed (`"Add FirmGen demonstration video"`, `f3aef38`), and pushed to `main`
- [x] Upload and README link verified on GitHub (`HTTP 200`, `18,094,319` bytes)
