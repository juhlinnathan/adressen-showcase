# Adressen.site

**Explore a Swedish property from the plot boundary to the placement of a window.**

[Visit Adressen.site](https://adressen.site/) · [Architecture](#technical-architecture) · [Roadmap](#roadmap) · [Contribute](CONTRIBUTING.md)

A homeowner considering an extension has two different questions. How much ground would the building cover? And would the new windows face the garden? Adressen.site brings property information, measurements and visual experiments into the same workflow so that people can examine both questions.

> **Project status** · This public showcase documents proprietary software. It contains documentation and images only. The application source remains private. No open-source license is granted here, and this repository makes no claim of open-source program eligibility or endorsement.

![Swedish Studio interface with a highlighted plot boundary, a red building and window dimensions in the right panel](images/studio.png)

*Studio prototype · The window editor shows width, height, sill height and distance along a wall. The yellow outline marks the plot. This development screenshot does not establish public availability.*

## What works today

The status below describes documented development builds as of 13 December 2026. Features may differ from the public website.

| Capability | Status | What the implementation demonstrates |
| --- | --- | --- |
| Property analysis | Implemented in development | Calculate plot area from usable boundary geometry and distinguish computed values from source data. |
| Building editor | Implemented in Studio | Edit a plan and inspect the same building in 3D. Adjust openings and review measurements. |
| Site analysis | Implemented in development | Explore sun exposure, terrain and potential surface runoff. Results depend on available inputs. |
| Planning information | Partial | Identify a relevant detailed development plan and reference documents. Extracting numerical restrictions consistently remains unfinished. |
| Walkthrough | Working prototype | Navigate between three synthetic viewpoints using pre-rendered imagery in a browser. |
| Renovation estimates and comparisons | In development | A complete comparison of alternative projects and their costs remains a roadmap goal. |

### Reading a result

Suppose a fictional plot measures 800 m² and a single building covers 120 m². Its footprint occupies 15% of the plot. Adding 24 m² without overlap brings that share to 18%. This example illustrates the calculation only. It cannot establish whether the extension is permitted. Check the applicable plan and consult the municipality before acting.

## Inside the walkthrough

![Prototype panorama viewer looking towards a dark entrance door and white-framed window](images/viewer.jpg)

*Viewer screenshot · The Swedish notice identifies the view as synthetic. The arrows link viewpoints. The small overlay is part of the development build.*

![Wide synthetic panorama showing a house, garden paths and pool](images/panorama.jpg)

*Rendering study · A wide preview of the entrance scene. This is a computer-generated image, not a photograph or a screenshot of the live website.*

## Technical architecture

| Layer | Responsibility |
| --- | --- |
| Property data | A service layer retrieves available records. The browser works with the resulting property information. |
| Analysis | Geometry and numerical calculations produce measurements. Source references and computed values help explain where a result came from. |
| Studio | React and TypeScript coordinate editing. React Three Fiber and Three.js display the shared building model in 3D. |
| Walkthrough prototype | Blender Cycles renders synthetic views in advance. A browser viewer displays WebP tiles and connects viewing positions. |

The editor and walkthrough serve different purposes. Moving a window changes the editable model. A previously rendered panorama still shows the old window until the affected view is rendered again. Keeping those views in sync is a release requirement.

## Roadmap

These are proposed milestones without promised release dates.

1. **Make plan limits traceable.** Link each extracted restriction to its source passage and leave ambiguous limits unresolved.
2. **Compare design alternatives.** Show changes in footprint and cost assumptions side by side using the same plot.
3. **Expand walkthrough coverage.** Connect viewpoints around a building, load a lightweight first view and retain it until the next view is ready. Refresh affected imagery after edits.
4. **Verify device performance.** Measure startup, memory use and interaction on physical devices. Keep software-rendered test results separate from hardware measurements.

### Design concepts

A module picker could open Studio with only the tools needed for a chosen task. A separate quality control could let a user favor detail over frame rate. These are interaction ideas. The screenshots above document earlier working builds and do not demonstrate these concepts.

## How to participate

[Open an issue](https://github.com/juhlinnathan/adressen-showcase/issues/new) to flag confusing wording, suggest an accessibility improvement or propose a fictional test case. Documentation corrections are welcome through pull requests. See the [contribution guide](CONTRIBUTING.md) for examples and privacy guidance.

The public discussion covers the showcase. Access to application code, private datasets and development systems is outside its scope.
