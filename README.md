# paindrawEM <img src="images/paindrawEM-logo.png" align="right" height="200" alt="paindrawEM logo" />

[![Tests](https://github.com/open-rsyd/PainDrawEM/actions/workflows/tests.yml/badge.svg)](https://github.com/open-rsyd/PainDrawEM/actions/workflows/tests.yml)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENCE)
[![PHP](https://img.shields.io/badge/PHP-%E2%89%A5%208.1-777bb4)](composer.json)
[![JSON schema](https://img.shields.io/badge/JSON%20schema-1.0-orange)](schema/paindraw_schema_1.0.json)

paindrawEM is a REDCap external module for collecting digital pain drawings. Participants draw on a background image, such as a body chart, directly in a REDCap instrument or survey. Each drawing is saved in the record as vector data (JSON). A PNG image of the drawing can also be saved.

The JSON files follow an open, documented [schema](schema/paindraw_schema_1.0.json). They can be analysed with the R package [paindrawR](https://github.com/steenharsted/paindrawR), which turns drawings into measures such as pain extent, overall and per body region, and into heatmaps across groups of participants.

## Collect with paindrawEM. Analyse with paindrawR.

<p align="center">
<img src="images/paindrawEM_and_paindrawR.png" width="100%" alt="Data flow from paindrawEM, paindraw_shiny, your own app or PNG images to paindrawR" />
</p>

## Features

- Interactive drawing canvas on REDCap instruments and surveys, with your own background image.
- Two drawing tools: **spray** (default), which fills areas with scattered points, and **pen**, which draws continuous lines.
- Configurable colour, line width, transparency, spray radius and spray density.
- Works with mouse, touch and stylus input.
- Saves each drawing as JSON (stroke coordinates and settings) and, optionally, as a PNG image.
- Checks the data on the server before saving: only drawings that match the JSON schema are stored.

## Requirements

- REDCap with External Module Framework version 16.
- PHP 8.1 or later.
- Optional: the PHP extension Imagick. If it is installed, the module writes the module version and drawing ID into the metadata of the saved PNG.

## Installation

1. Download the module and place it in the REDCap `modules` directory. The directory name must end with the module version, for example `paindrawem_v1.0.0`. The module reads its version from the directory name and writes it into every saved drawing. Drawings are not saved if the directory name has no version.
2. Enable the module for the system: **Control Center → External Modules**.
3. Enable the module for your project: **External Modules → Manage → Enable a module**.

See the REDCap documentation on external modules for details.

## Configuration

Configure the module per project under **External Modules → Manage → paindrawEM → Configure**.

Each canvas is set up as one block of settings and belongs to one instrument. An instrument can have only one canvas. To use a canvas on several instruments, for example the same body chart at baseline and follow-up, add a block for each instrument.

| Setting | Required | Default | Description |
|---|---|---|---|
| Instrument | Yes | | The instrument that shows the canvas. |
| Canvas field | Yes | | A file upload field on the instrument. The canvas replaces the upload button, and the JSON file is stored in this field. |
| Image file | Yes | | The background image. Supported formats: JPEG, PNG, WebP, AVIF and BMP. Without an image, no canvas is shown. |
| Image store field | No | | A second file upload field on the same instrument, where a PNG copy of the drawing is stored. |
| Canvas width / height | No | Size of the image | Canvas size in pixels. |
| Drawing tool | No | Spray | `spray` or `pen`. |
| Line width | No | 3 | Width of lines or spray points in pixels. |
| Line color | No | `#fc3d03` (red) | HEX colour. Invalid values fall back to the default. |
| Transparency | No | Pen 0 %, spray 90 % | 0–100 %. Each stroke has uniform transparency; overlapping strokes add up. |
| Spray radius | No | 5 | Radius of the spray in pixels. |
| Spray density | No | 15 | Number of spray points drawn per coordinate. |

## Using the canvas

Participants draw on the background image with a mouse, a finger or a stylus. Below the canvas are two buttons:

- **Reset** clears the drawing.
- **Download copy** downloads a PNG of the current drawing for the participant's own use.

The drawing is saved when the participant saves the instrument or submits the survey. Empty drawings are not saved.

## Data output

### JSON

Each drawing is stored as a JSON file in the canvas field, following [JSON schema 1.0](schema/paindraw_schema_1.0.json). Export the files like any other file upload field: through the REDCap API, or by downloading them from the record.

The file contains information about the drawing and a list of strokes.

| Field | Description |
|---|---|
| `schema_version` | Version of the JSON format (`"1.0"`). Versioned separately from the module. |
| `module_version` | Version of the module that wrote the file, e.g. `"1.0.0"`. |
| `app` | `"paindrawEM"`. |
| `drawing_id` | `PID<project>-R<record>-F<field>-E<event>-I<instance>`. |
| `timestamp` | Time of saving, UTC, `YYYY-MM-DDTHH:MM:SSZ`. |
| `width`, `height`, `units` | Canvas size in pixels (`units` is always `"px"`). |
| `template_file`, `template_md5` | File name and MD5 checksum of the background image. |
| `strokes` | The strokes, in drawing order. |

Each stroke contains:

| Field | Description |
|---|---|
| `stroke_id` | Stroke number, starting at 1. |
| `draw_input_type` | `"mouse"` or `"touch"`. A stylus is recorded as one of these, depending on the device. |
| `tool` | `"spray"` or `"pen"`. |
| `color` | `#RRGGBB`. |
| `line_width` | Line width in pixels. |
| `spray_density`, `spray_radius` | Spray settings. `null` for pen strokes. |
| `alpha` | Opacity from 0 (invisible) to 1 (opaque). |
| `scale_factor` | Displayed width divided by canvas width. |
| `device_pixel_ratio` | Pixel ratio of the participant's screen. |
| `points` | `[x, y]` coordinates in canvas pixels: integers with `0 <= x <= width` and `0 <= y <= height`. A stroke that leaves the canvas is recorded on its edge. |

### PNG (optional)

If an image store field is set, a PNG of the drawing, as the participant saw it, is stored in that field as well.

## Analysis with paindrawR

[paindrawR](https://github.com/steenharsted/paindrawR) is an R package for importing, quantifying, analysing and visualising pain drawings from paindrawEM.

## Related software

- [paindrawR](https://github.com/steenharsted/paindrawR): R package for analysing pain drawings.
- [paindraw_shiny](https://github.com/steenharsted/paindraw_shiny): browser-based app that collects pain drawings in the same JSON format, without storing data on a server.

Other applications can produce files that paindrawR reads by following the [JSON schema](schema/paindraw_schema_1.0.json).

## Limitations

- An instrument can have only one canvas.
- The canvas needs a modern browser with HTML5 canvas and JavaScript.
- The module collects and stores drawings. It does not interpret them clinically.
- Only the participant-facing text (the buttons) can be translated. Translations are available in English and Danish.

## Citation

A paper describing paindrawEM and paindrawR is in preparation. Until it is published, please cite the software and state the version you used:

> Haakonsson AK, Harsted SF, O'Neill S. *paindrawEM: a REDCap external module for collecting digital pain drawings* (version x.y.z) [Computer software]. 2026. https://github.com/open-rsyd/PainDrawEM

If you analyse the data with paindrawR, please cite paindrawR as well.

## Authors

| Name | Affiliation | Role |
|---|---|---|
| Anders Kristian Haakonsson | OPEN // Open Patient data Explorative Network | Software (lead developer) |
| Steen Flammild Harsted [![ORCID](https://img.shields.io/badge/ORCID-0000--0002--1879--2224-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-1879-2224) | SDU Health Informatics and Technology, The Maersk Mc-Kinney Moller Institute, University of Southern Denmark | Conceptualization, specification, testing and validation, funding acquisition |
| Søren O'Neill [![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8064--7001-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-8064-7001) | Department of Regional Health Research, University of Southern Denmark; Spine Centre, Lillebaelt Hospital, Kolding | Conceptualization, specification, testing and validation, funding acquisition |

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

© 2026 OPEN // Open Patient data Explorative Network.

paindrawEM is free software, licensed under the [GNU General Public License v3.0 or later](LICENCE).
