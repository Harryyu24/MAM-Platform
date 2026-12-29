# MAM Platform · User Guide

[简体中文](USER_GUIDE.zh-CN.md) · [Project home](../README.md)

**Understand → Model → Improve**

MAM supports mathematical inquiry in SketchUp: students explain a problem, build a model, compare it with their intentions, and improve it. This guide describes the V1.9.7 workflow for teachers and students.

**Time-limited release, valid through 30 June 2027 (inclusive).** The extension uses the computer’s local date. A reminder appears on 24 June. Modules 01–09 stop working on 1 July 2027. Existing models are preserved.

Check the signature in Extension Manager. Quit and restart SketchUp and confirm that V1.9.7 appears. Test with a copy of your model before class.

## Download and installation

1. Read the release notes, validation status and known limitations for [V1.9.7](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7). Download the RBZ attached to that release.
2. Save your SketchUp work and keep a backup of any existing installation package and test model.
3. In SketchUp, choose **Extensions → Extension Manager → Install Extension**, select the downloaded `.rbz`, and follow the prompts. This menu sequence follows [SketchUp's official installation instructions](https://help.sketchup.com/en/extension-warehouse/installing-trial-extension).
4. Open **Extensions → MAM Platform** or its toolbar button. Begin with a new test model and confirm the installed version before a lesson.

If installation or loading fails, keep the error message and check the release instructions. Do not treat this guide as confirmation that a particular SketchUp version is supported.

## Start with the shared geometry workspace

Work outside group/component editing mode. Create a shape with **基本图形库 / Basic Shapes**, or select suitable geometry in SketchUp.

The **A–F** slots hold separate geometry copies in the current SKP:

- Choose a slot, select geometry, then click **存入所选图形** to store a copy.
- **调用副本** brings an independent copy into the scene. The stored copy remains available.
- **清除** clears the selected slot. Replacing an occupied slot asks for confirmation.
- Choose input slots in a modeling module and optionally choose a slot for its result. Save the SKP to retain its workspace data; use **刷新 / Refresh** after changing files or undoing workspace operations.

Keep the original geometry while comparing alternatives. Slot data belongs to the current model, rather than a shared library across all SKP files.

## Choose a module

| Module | What to do | What to check |
| --- | --- | --- |
| **01 Motion Generation** | Extrude a planar face; revolve a profile; sweep along a path; loft between two sections. | Direction, axis, distance and matching vertices. Revolve/sweep/loft require suitable profiles; read the operation hint. |
| **02 Geometric Transformation** | Translate, rotate, reflect, scale, shear or array a copy. | World axes, reference point and array count. The count includes the starting copy. |
| **03 Boolean Operations** | Choose two closed solids A and B; generate union, intersection or difference. | Difference means **A − B**. An open surface is not a closed solid. Availability depends on native SketchUp capabilities. |
| **04 Parametric Modeling** | Choose one of six model types, vary its parameters, then create or update a model. | Units, formula, shape and the difference between a surface and a solid. |
| **05 Projection & Views** | Select one three-dimensional group/component, or complete connected geometry, then choose a view. | Front is viewed from −Y, top from +Z, left from −X, and isometric from +X/−Y/+Z. Switching views changes the camera. |
| **06 AI Generate Object** | Compose and copy an English prompt, then open Meshy for an external generation task. | Proportions, symmetry, connectivity and the resulting geometry. |
| **07 AI Render** | Compose and copy an English prompt, then use a model image or sketch with Veras externally. | Whether the visual result preserves the intended massing, openings and proportions. |
| **08 Inquiry I — Spatial Modeling** | Observe and reconstruct a target. | Compare its dimensions with section and profile evidence. |
| **09 Inquiry II — Programmable Geometry** | Select a structure and vary one parameter. | Compare simulation with measurement. |

### Read previews carefully

Drag the 01–04 interactive preview to rotate it, use the wheel to zoom, and double-click to reset. For 01–03, **读取输入图形预览** reads a snapshot of the chosen input; read it again after changing the source geometry.

The labels distinguish **mathematical examples**, **actual input snapshots** and **actual operation results**. Examples are not the selected student's model. Arbitrary motion and Boolean results are shown after the SketchUp operation, rather than computed in advance in the preview. Module 02 can preview transformations of its input snapshot.

Previews use simplified shading and depth ordering. Wireframes may include obscured edges; they are not exact hidden-line drawings. Complex objects may exceed the snapshot limit. Inspect the SketchUp model when a preview is unavailable or ambiguous. Observing a preview alone does not create formal geometry; **执行生成** does.

## Work with parameterized models

Lengths are entered in **millimetres**; angle controls use **degrees**. Model type is a discrete choice. Within that type, size and shape parameters vary within the displayed bounds; side and segment counts are integers.

| Model | Main parameters and mathematical meaning |
| --- | --- |
| **Wave Surface** | Width W, depth D, amplitude A, cycle count f and resolution; $z=A\sin\left(\frac{2\pi fx}{W}\right)\cos\left(\frac{\pi y}{D}\right)$. Setting A=0 gives a plane. |
| **Regular Prism** | Number of sides n, side length s and height h; `V = ns²h / (4 tan(π/n))`. The side-length control is not a radius. |
| **Conical Frustum** | Bottom/top **radii**, height and circular segments. Equal radii give a cylinder-like polygonal approximation. |
| **Surface of Revolution** | End radius R, bulge B, height and segments; `r(t) = R + B sin(πt)`, with t from 0 to 1. |
| **Twisted Prism** | Side count, side length, height, total twist angle and height levels. The top section rotates relative to the bottom. |
| **Radial Ripple** | Radius R, amplitude A, cycle count f and subdivisions; $z=A\cos\left(\frac{2\pi f\rho}{R}\right)$, where ρ is distance from the center. |

Wave and ripple models have **zero thickness**. The other four are designed as closed, faceted solids. Circular and curved shapes are discretized approximations; increasing subdivisions changes the approximation and workload, not the underlying formula.

For a first model, adjust parameters in the preview and click **创建新模型**. To revise one, select the MAM parametric group, click **读取所选模型**, adjust parameters, then click **更新当前模型**.

**实时更新模型 / Live update** is optional: once enabled and a target is created or read, parameter changes can automatically modify that target. Leave it off while predicting or comparing changes. Updating rebuilds the group's internal geometry while retaining its outer transformation; do not add unrelated objects inside that group before updating. Changing model type unbinds the previous target. Use copies for alternatives, and save your work.

### Reading sections and cycle counts

For prisms, frustums, surfaces of revolution and twisted prisms, the section moves from the base at t = 0 to the top at t = 1. For a frustum, $z=ht$ and $r=R_0+(R_1-R_0)t$. Wave surfaces use height maps. Radial ripples use a profile from center to edge. Preview guides are not saved as model geometry.

The cycle count is $f=\frac{L}{\lambda}$. Measure both lengths in the horizontal plane. The wave path spans the width along the centerline. The ripple path spans one radius. Earlier wave parameters are converted on load to preserve the shape.

## 05 Projection & Views

Explore extrusions and stacked cubes in the built-in classroom or switch between orthographic views of a selection in SketchUp.

## Use AI as a design partner

In 06 or 07, choose design dimensions and constraints, click **生成 / 更新提示词**, edit the English text if needed, and copy it. These two modules assemble the prompt locally without calling an AI API or automatically sending models, images or prompts to an external site. Opening a site is a separate action. Teachers should check the external service's terms, account requirements and any fees before classroom use.

Click **保留本轮为对照** before changing a dimension. The comparison shows changed menu parameters and preserves the previous prompt; inspect manual text edits as well. This history belongs to the current MAM window and is lost when it closes. Keep your own task record if needed, without student personal information.

AI output is stochastic. A request for symmetry, exact proportions or a certain number of parts is not a guarantee. Repeat generations, examine constraint failures, and distinguish image appearance from measurable three-dimensional geometry. Do not attribute every difference between two outputs to the one parameter you changed. Task illustrations are not generated outcomes or student work.

## 08 Inquiry I — Spatial Modeling

Complete S, S+ and H in order, with up to three rounds per level. Observe the target before starting. The controls are locked until the timer starts. Returning from practice in 04 brings up a new case. Once started, each question allows 60 seconds. You can submit early. Switching modules and closing the panel are locked until submission. Timeouts submit automatically.

- **S** Reconstruct a regular prism, a frustum and a surface of revolution from written dimensions. Results appear after all three submissions. All three must be correct. Record grade, class and name after passing. Use a classroom alias on shared computers.
- **S+** Read the dimensions from the drawing. Rotate or zoom each preview independently. Complete the set correctly to pass. Only missed questions carry into a retry.
- **H** Compare the target with a height map, a horizontal cross section or a radial profile of your model. Each submission is marked immediately. The trophy requires one correct answer in grades 5–6, two in grade 7 or three in grades 8–9. Finish any remaining questions to earn one rocket per extra correct answer.

Restarting SketchUp clears temporary progress. The default bank retains the best achievement and registration details locally. A computer reset may erase them. Remove student details from public reports.

Module 08 starts with nine tasks. Select **Load project** for a teacher-provided bank. Restarting restores the default bank. Select **Export inquiry report** before leaving the session.

## 09 Inquiry II — Programmable Geometry

Choose F1 for load bearing or F2 for deformation. In F2, keep slit length fixed and predict how spacing will affect extension. Change the spacing, inspect the simulation and record how the result compares with the prediction. Measure a physical sample separately to test its real behavior. A teacher can also supply a project. Export a report before leaving.

## Teacher Portal

1. Open **Teacher Portal** at the top right and enter the teacher passcode. Sign-in connects independently of 3D workspace initialization.
2. Select **Load demo** for sample records. For classroom work, select **Import reports** and choose several JSON files or the assignment folder. Check the project and version, choose the group and review sample sizes and missing values.
3. Compare a student's original task, submitted values and parameter history. Ask what change they expected in the cross section when they adjusted one parameter. A recorded action alone cannot establish understanding.
4. For online use, open **AI settings** and set a model and data mode for each service. Avoid storing keys on shared accounts. Review the individual analysis preview and remove identifying information before sending it. Online student hints start disabled after a restart.

Group statistics run locally. Individual AI feedback and online student hints are optional and may incur OpenAI API charges. Check school authorization and privacy requirements before use. Store plaintext JSON reports in a restricted folder because they may include student details.

## Three inquiry tasks

1. **Predict before changing a prism.** Keep n=6 and s=40 mm; compare heights 60 and 120 mm. Predict the volume ratio from the formula, then inspect the models. Explain why changing n instead is a different experiment.
2. **Read an asymmetric solid from several views.** Build a stepped shape, sketch your predicted front/top/left views, then use 05. Discuss whether a front view alone uniquely determines a solid. Account for the preview's hidden-line limitation.
3. **Evaluate an AI constraint.** Request a bilaterally symmetric chair with exactly four legs. Save the prompt, generate several results externally, and record which constraints each result meets. Change only the material for another round, while considering randomness when comparing outputs.

Teachers can ask students to keep a short record: prediction, parameter values, observed result, mathematical explanation and next revision. These tasks specify investigations, not claimed experimental results.

## Report a problem

Use the project's [Issues](https://github.com/Harryyu24/MAM-Platform/issues) to report the installed version, operating system, SketchUp version, module, steps, parameter values, expected result and actual result. Remove personal information from screenshots and error messages. An automated or preview check is not a SketchUp installation or native-operation test.
