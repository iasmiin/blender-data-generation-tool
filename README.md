# Synthetic Data Generation Tool for Blender

A Blender add-on, written in Python, that automates the creation of **synthetic image datasets of machine elements** for training deep learning models.

![Synthetic images of an ISO 1481 screw rendered from different camera angles](docs/images/sample_output_grid.png)

*Images generated automatically by the tool from a single 3D model (ISO 1481 tapping screw), one image per camera angle.*

## About the project

Developed in 2023 as my Undergraduate Final Year Project in Mechatronics Engineering at IFSC (Instituto Federal de Santa Catarina), with the theme *"Development of a Computational Tool for Generating and Organizing Augmented Synthetic Data of Machine Elements"*.

Collecting and labeling real photos of mechanical parts is slow and expensive. This tool takes 3D models (STL, PLY or WRL), applies realistic materials and standard views, and renders each part from many camera angles. The images are saved and named by class, ready to be used as a training dataset.

> **Resumo em português:** add-on em Python para o Blender que automatiza a geração de datasets de imagens sintéticas de elementos de máquinas para o treinamento de redes neurais. Projeto de TCC em Engenharia Mecatrônica (IFSC, 2023).

## Features

- **Language selection:** interface available in English and Portuguese.
- **Collection creation:** organize 3D models into collections, one per class.
- **Batch model import:** import every STL, PLY or WRL file from a folder at once.
- **Material and view presets:** stainless steel, galvanized steel, zinc-plated steel, alloy steel, brass and bronze; isometric, front, back, top, bottom, left and right views.
- **Scene setup:** adds lighting and prepares the scene for rendering.
- **Automated rendering:** a camera orbits each object on a circular path sized to the part and renders one image per configured angle, for every object in every collection.

## Interface

The tool adds a **Panel** tab to Blender's 3D Viewport sidebar, with one section for each step of the workflow:

![Add-on panels in the Blender sidebar](docs/images/panel-interface.png)

## Installation

1. Download or clone this repository.
2. Compress the `scripts/` folder into a `.zip` file.
3. In Blender, go to **Edit > Preferences > Add-ons > Install**, select the `.zip` file and enable the add-on.
4. Open the 3D Viewport sidebar (`N` key) and select the **Panel** tab.

## How to use

1. **Select Language:** choose English or Portuguese.
2. **Create Collection:** enter a collection name and the folder where rendered images will be saved, confirm both fields and click **Create Collection**.
3. **Import Models:** enter the folder that contains the 3D models, choose the file format and click **Import Models**.
4. **Model Appearance:** choose a view, a material and the target collection, then click **Apply Changes**.
5. **Set Up Scene:** click **Set Up Scene** to add lighting.
6. **Render Collections:** enter the angle between frames (for example, `15` renders 24 images per object), click **Set Frames** and then **Render Collections**.

Images are saved as `<collection>_Frame_<angle>.png` in the output folder of each collection.

## Example

The [`examples/`](examples) folder contains a sample model and its output:

- [`examples/sample_data/`](examples/sample_data): ISO 1481 tapping screw (STL) and its specification.
- [`examples/output/`](examples/output): images rendered by the tool.

Flowcharts of each panel's logic are available in [`docs/flowcharts/`](docs/flowcharts).

## Project structure

```
blender-data-generation-tool/
├── README.md
├── LICENSE
├── scripts/                  # Blender add-on
│   ├── __init__.py           # Add-on metadata and registration
│   ├── main.py               # Registers panels, operators and properties
│   └── panels/
│       ├── language_panel.py
│       ├── collection_panel.py
│       ├── import_panel.py
│       ├── material_panel.py
│       ├── scene_panel.py
│       └── render_panel.py
├── docs/
│   ├── images/               # Screenshots of the interface and results
│   └── flowcharts/           # Flowcharts of each panel
└── examples/
    ├── sample_data/          # Sample 3D model
    └── output/               # Sample rendered images
```

## Requirements

- Blender 3.0 or higher (Blender's bundled Python is used).

## Author

**Iasmin Bordin**, Mechatronics Engineer (IFSC)
[LinkedIn](https://www.linkedin.com/in/iasmin-bordin-b38487222/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
