[PPM Calculator and Simulation-ABOUT.md](https://github.com/user-attachments/files/29729865/PPM.Calculator.and.Simulation-ABOUT.md)
# About IES PPM Calculator PRO

## Why this tool exists

Camera placement in CCTV/VSS (Video Surveillance System) design isn't just about coverage — it's about whether the footage a camera captures actually meets the **operational requirement** it was designed for. A camera can "see" a corridor and still fail to produce footage sharp enough for facial recognition or identification in an incident review.

The **DORI model** (Detection, Observation, Recognition, Identification) is the accepted way to define that requirement, and **Pixels Per Meter (PPM)** is the metric used to verify it. Regulators such as **SIRA (Security Industry Regulatory Agency, Dubai)** publish minimum PPM thresholds for each DORI classification under their **V2.0 compliance framework**, and any CCTV design submitted for approval needs to demonstrate that every camera's calculated PPM meets the threshold for its intended purpose.

In practice, this calculation depends on several interacting variables — sensor size, resolution, focal length, mounting height, target height, and distance — and getting any one of them wrong changes the result. Doing this by hand across a project with dozens or hundreds of cameras is slow and error-prone. This tool automates it.

## What it does

**IES PPM Calculator PRO** takes the standard optical geometry inputs for a single camera and:

1. Derives the **slant distance** to the target and the resulting **tilt angle**.
2. Calculates the **field of view width** at that distance, based on sensor size and focal length.
3. Converts that into **Pixels Per Meter**.
4. Checks the PPM result against all five SIRA DORI thresholds simultaneously, and flags PASS/FAIL against whichever specific requirement (Identification, Recognition, Observation, Detection, or Monitoring) the camera has been assigned to meet.
5. Logs the camera into a running **project registry**, so an entire site's camera schedule can be built up, reviewed, reordered, and exported as a single compliance record.

The goal is to let a designer iterate quickly — adjust a focal length or mounting height and immediately see whether the camera now passes its required DORI classification — rather than recalculating manually every time a design assumption changes.

## Design philosophy

- **Zero-install, zero-dependency.** The entire tool is one HTML file. There's nothing to configure, no server to stand up, and no account to create. It works the same on a job-site laptop with no internet as it does anywhere else, aside from the one CDN chart library.
- **Self-contained project files.** The "Save Progress" export embeds the current project data directly back into a new copy of the HTML file, so a saved project *is* a working copy of the tool, pre-loaded with that project's data — no separate database or file format to manage.
- **Field-usable.** The responsive, mobile-first layout means it's usable on a tablet or phone during a site survey, not just at a desk.
- **Transparent math.** The PPM/FOV/tilt calculation is plain, auditable JavaScript — nothing is a black box, and the formulas are documented in the README for anyone who wants to verify or adapt the logic.

## Background

This tool was built by a security systems design practitioner working on physical security and CCTV/VSS design across large-scale developments, drawing on real project experience where SIRA STRA (Security Threat and Risk Assessment) submissions require documented, defensible PPM justification for every camera in a design. It's part of an ongoing personal portfolio of self-contained, single-file engineering tools built to solve specific, recurring problems encountered in day-to-day security systems consulting work — built to be genuinely useful first, and shareable second.

## Status

Actively maintained and iterated. Version history has progressed through SIRA amendment updates and UI/UX refinements; this repository reflects the current stable release.
