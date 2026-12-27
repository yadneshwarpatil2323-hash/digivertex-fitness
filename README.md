# DIGIVERTEX Fitness

Two interactive gym website prototypes for visitors who want to see the training space before planning a visit.

**[Open the live demo gallery](https://yadneshwarpatil2323-hash.github.io/digivertex-fitness/)**

| [MD Fitness](https://yadneshwarpatil2323-hash.github.io/digivertex-fitness/md-fitness/) | [Supreme Fitness](https://yadneshwarpatil2323-hash.github.io/digivertex-fitness/supreme-fitness/) |
| --- | --- |
| [![Strength equipment at MD Fitness](md-fitness/selectorized_training_machines.webp)](https://yadneshwarpatil2323-hash.github.io/digivertex-fitness/md-fitness/) | [![Supreme Fitness gym floor](supreme-fitness/assets/57538.jpg)](https://yadneshwarpatil2323-hash.github.io/digivertex-fitness/supreme-fitness/) |
| Choose **Explore in 3D**, then switch between cardio and strength to compare the two floors. | Choose **3D Gym Tour**, then compare the layout with the gallery and explore membership options. |

**Demo scope** — The 3D layouts are illustrative. Forms use sample information and do not reserve visits. Use fictional details only.

## How the release is organized

The [gallery](index.html) is a lightweight HTML page with a responsive grid. Each gym has a separate entry page and asset folder, so visitors can open either demo directly. The gallery links to the experiences without loading either gym's JavaScript bundles up front.

| Path | Contents |
| --- | --- |
| [md-fitness/](md-fitness/) | Page, WebP photography, a GLB scene and compiled assets for the arena and player |
| [supreme-fitness/](supreme-fitness/) | Page, gym photos, styles and compiled JavaScript for the tour and physics |
| [index.html](index.html) | Shared project selector and demo disclaimer |

This repository contains the **static release** served by GitHub Pages. The editable application components and build configuration are outside this release.

## Preview locally

With Git and Python 3 installed, run the following from a terminal.

```bash
git clone https://github.com/yadneshwarpatil2323-hash/digivertex-fitness.git
cd digivertex-fitness
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local gallery](http://127.0.0.1:8000/) and select a gym. Serving over HTTP lets the browser load JavaScript modules and scene assets. Keep the folder structure intact.

## Review checklist

- Open both cards from the gallery and refresh each gym's direct URL.
- On a narrow screen, check that the gallery stacks vertically and navigation stays reachable.
- Open each tour and check the controls, asset loading and return path on the target device.
- Confirm that demo forms communicate their sample-only status before entering any information.
