`JSOMR2MEI` adds one Rodan job

---

## JSOMR to MEI
Given a JSOMR file that contains `glyphs`, `page` and `staves`, generates and outputs a valid [MEI](http://music-encoding.org/) file. This file can then be viewed and edited in a tool like [Neon](https://github.com/DDMAL/Neon2).

### Inputs
**JSOMR** - a [`JSOMR`](https://github.com/DDMAL/JSOMR2MEI/wiki/JSOMR) file that contains `glyphs`, `page` and `staves`  

### Outputs
**MEI** - a [`MEI`](http://music-encoding.org/) file  
This file is generated according to the [MEI 4.0](http://music-encoding.org/guidelines/dev/content/) specifications for Neume Notation.

<!-- ### Settings
**[Classifcation Spec](neume-classifier-specification)**  
This informs how to correctly translate neume classes into its corresponding MEI tags, including information like relative pitches, multi-pitch neumes, and positioning.

| Type | Options | Default |
|:-------:|:-------:|:-------:|
| Choice |[[`Complex Neumes`](ClassifierSpecs#Complex), [`Neume Components`](ClassifierSpecs#Components), [`Neume Mappings`](ClassifierSpecs#Mappings)]| [`Neume Components`](ClassifierSpecs#Components)| -->

---

## OMR Workflow

![OMR_wf]

Example of one possible workflow in the context of Rodan:

![images/OMR_wf_rodan]

The exact process for converting image layers into MEI is highly dependant upon the [classifier spec](Neume-Classifier-Specifications) to be used. Each spec has different needs and works best under certain conditions. However the basic workflow of the OMR process can be generalized into the following steps:



##### 1. Staff Discovery & Post-Processing
Apply image processing to image of staves. Find staves using Miyao algorithm. Process staves for pitch finding next.

| Jobs | Inputs | Outputs | Notes |
| :-:  | :-:    | :-:     | :-:   |
| `Binarization` | *RGB image* | *B&W image* | Any job that converts an RGB image into a ONEBIT image is sufficient. The input image should be an isolated layer of staves. |
| `Dilation` |  *B&W image* | *Dilated image*| Setting the dilation `Amount` higher than the default of 3 can help in recognizing thin staff lines, but also increases the likelihood of false line positives from noise on the page. In this scenario, it might be helpful to add a `Despeckle` job before or after this job to remove noise. |
| `Miyao Staff Finder` |  *Dilated image* | *Comprehensive miyao results*|_|
| `Staff Processor` (a.k.a. `aOMR Miyao Staff Finding` job) |  *Comprehensive miyao results* | *JSOMR [`page`, `staves`]* | It is essential that `Interpolation` is set to true. |

##### 2. Glyph Separation & Classification
Separate glyphs into connected components. Split into *simple glyphs* (if using the Split Component Based spec). Regroup and classify glyphs in preparation of pitch finding next.

| Jobs | Inputs | Outputs | Notes |
| :-:  | :-:    | :-:     | :-:   |
| `Binarization` | *RGB image* | *B&W image* | Any job that converts an RGB image into a ONEBIT image is sufficient. The input image should be an isolated layer of neumes. |
| `CC Analysis` | *B&W image* | *Glyphs*|_|
| `Diagonal Neume Slicing` | *Glyphs* | *Glyphs* | **Only include this job if using the [Split Component Based](Neume-Classifier-Specifications#split-component) spec.** Use the default settings or see the [wiki](https://github.com/DDMAL/diagonal-neume-slicing/wiki/Usage) for an in depth explanation.
| `Classifier` | *Glyphs*<br><br>*Training data*<br><br>*Feature weights* | *Classified Glyphs* | See [classifier specs](Neume-Classifier-Specifications) for more details on how to properly classify training data. |

##### 3. Pitchfinding & Mei generation
Combine the outputs of the previous two steps to find neume pitches. Generate the final MEI document from the JSOMR input including all information about page elements. This is more or less a pass through process without any need for

| Jobs | Inputs | Outputs | Notes |
| :-:  | :-:    | :-:     | :-:   |
| `Heuristic Pitch Finding` | *Classified Glyphs*<br><br>*JSOMR [`page`, `staves`]* | *JSOMR [`glyphs`, `page`, `staves`]* |_|
| `JSOMR to MEI` | *JSOMR [`glyphs`, `page`, `staves`]* | *MEI*|_|


<!-- Images -->
[OMR_wf]: images/OMR_wf.png
[OMR_wf_rodan]: images/OMR_wf_rodan.png