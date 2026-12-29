# MAM Platform

**Mathematical Application & Modeling**

**Understand → Model → Improve**

[简体中文](README.zh-CN.md) · [Download V1.9.7](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) · [User guide](docs/USER_GUIDE.md) · [Release notes](CHANGELOG.md) · [Feedback](https://github.com/Harryyu24/MAM-Platform/issues)

MAM Platform brings mathematical exploration into SketchUp. Designed for primary and secondary education, it helps students connect formulas, parameters and geometric transformations with three-dimensional models.

Students make mathematical decisions, examine results and improve their designs. Deterministic tools support calculation and modeling; generative AI offers further design exploration.

## Availability

**V1.9.7 is available.** Download [MAM_Platform_V1.9.7.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/MAM_Platform_V1.9.7.rbz) and its [SHA-256 checksum](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/SHA256SUMS.txt).

**Time-limited release, valid through 30 June 2027 (inclusive).** The extension uses the computer’s local date. A reminder appears on 24 June. Modules 01–09 stop working on 1 July 2027. Existing models are preserved.

The signed package retains its original DEV label and pre-signing notes. Check the signature in Extension Manager. Quit and restart SketchUp and confirm that V1.9.7 appears. Test with a copy of your model before class.

**V1.9.7** connects each model to a record of how students developed it. Students can export inquiry reports from 08 and 09. Teachers can import reports in batches, compare tasks and review the sequence of parameter changes before deciding what to ask next.

Group statistics run locally. Individual AI feedback and online student hints are optional and may incur OpenAI API charges. Check school authorization and privacy requirements before use. Store plaintext JSON reports in a restricted folder because they may include student details.

---

## Recent Seminar Activities

### Paper Worlds — MAM Winter Geometry Art Project 2026–27

Explore the intersection of mathematics, geometry, architecture and paper engineering. Design a three-dimensional pop-up structure that folds flat into a single sheet of paper.

- **Participants:** Grades 5–8
- **Online Submission Deadline:** February 16, 2027 (Shanghai Time)
- **Shortlisted Physical Models Due:** February 22, 2027

**[Visit the Project Website · Student Guide · Online Submission](https://hallowed-geranium-a44.notion.site/Paper-Worlds-44506719ea68812cb85be2ac99c3f36c)**

---

## Nine connected tools

| Module | Tool | Explore |
| --- | --- | --- |
| 01 | Motion Generation | Extrusion, revolution, sweep and loft |
| 02 | Geometric Transformation | Translation, rotation, reflection, scaling, shear and arrays |
| 03 | Boolean Operations | Union, intersection and difference of solids |
| 04 | Parametric Modeling | Six model families with cross sections, height maps and radial profiles |
| 05 | Projection & Views | Front, top, left and isometric orthographic views |
| 06 | AI Generate Object | Structured prompts and guided exploration with Meshy |
| 07 | AI Render | Structured prompts and visual exploration with Veras |
| 08 | Inquiry I — Spatial Modeling | Reconstruct models and review parameter changes |
| 09 | Inquiry II — Programmable Geometry | Design structures and compare simulated and measured results |

The shared geometry workspace provides **A–F storage slots** for independent copies of geometry. Parametric models include a wave surface, regular prism, conical frustum, surface of revolution, twisted prism and radial ripple surface.

## From a question to a better model

1. **Understand:** identify the quantities, relationships and constraints in a problem.
2. **Model:** choose a geometric construction, adjust parameters and inspect its structure.
3. **Improve:** compare the result with the intended constraints, explain differences and revise.

For example, vary the number of sides of a regular prism while holding its side length and height fixed. Predict how the footprint and volume will change, then use the model to examine your reasoning. See the [user guide](docs/USER_GUIDE.md) for further tasks.

## Mathematical tools and AI

Modules **01–05** use deterministic mathematical and geometric operations. Curved models are discretized, so segmentation affects their approximation. Lightweight previews communicate structure; they do not provide engineering rendering or exact hidden-line classification. Motion and Boolean examples are labeled illustrations; actual results depend on SketchUp operations.

Modules **06–07** compose editable English prompts locally and provide links to external AI services. These two tools do not call third-party AI APIs or automatically upload models, images or prompts. Using an external service is a separate, user-initiated step and may require an account or payment.

AI outputs can vary and may violate proportions, symmetry or topology. Evaluate the constraints explicitly; differences between two generations cannot all be attributed to one changed prompt parameter. Prompt comparisons are retained within the current dialog session.

## Installation and first use

Download the `.rbz` installer from the [V1.9.7 release](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) and follow the [installation and user guide](docs/USER_GUIDE.md). Back up existing models before installing an update. MAM runs as a SketchUp desktop extension.

## Lightweight classroom HTML tool

[**MAM Projection Lab V1.0**](classroom-tools/projection-lab/README.md) is a lightweight HTML resource for teacher-led demonstrations of **three-view orthographic projection**, with **bilingual Chinese/English labels for key tasks and views**. Controls and detailed guidance are primarily in Chinese. Its single protected file is about **207 KiB**, making it convenient to save and use on teaching computers independently of the SketchUp extension.

[Download HTML](https://github.com/Harryyu24/MAM-Platform/raw/refs/heads/main/classroom-tools/projection-lab/MAM_Projection_Lab_V1.0_Protected.html). Obtain the display password from the resource provider before class; see the [quick-start guide](classroom-tools/projection-lab/README.md).

## Feedback

Use the [bug report or teaching idea forms](https://github.com/Harryyu24/MAM-Platform/issues/new/choose). Include the MAM version, SketchUp version, operating system, reproduction steps and expected result. English and Chinese reports are welcome. Remove student information, credentials and confidential teaching materials before posting.

For questions about using or redistributing MAM, contact the maintainer through [Issues](https://github.com/Harryyu24/MAM-Platform/issues). SketchUp, Meshy and Veras are third-party products; their respective terms apply.
