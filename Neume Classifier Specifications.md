A neume classifier specification refers to a method for categorizing neume glyphs into class names. These are divided into 3 types, based on the grouping and splitting processes applied to a page's *connected components* before classification.  

These specifications are [`Split Component`](#split-component), [`Non-Split Component`](#non-split-component) and [`Neume`](#neumed) based.

#### Terminology  
* *glyph* - a binary image or portion of an image stored inside a [Gamera image](https://gamera.informatik.hsnr.de/docs/gamera-docs/image_api.html)

* *connected component* - a type of glyph in which every pixel is fully attached without gaps  
The [`rodan`](https://github.com/DDMAL/Rodan) job `CC Analysis` separates every grouping of black pixels in an image into a list of connected glyphs

* *simple glyph* - a glyph classifiable as a single [*neume component*](#neume-component)
* *complex glyph* - a glyph classifiable as multiple [*neume components*](#neume-component)


#### Neume Components
A Neume Component is any of a set of basic neume glyphs `[punctum. inclinatum, ligature]`. From only these components, all neumes can be constructed. Ligatures are unique in that they contain an interval in their name; for example, a ligature that descends by a second would be called a `ligature2`.

|`punctum`        |`inclinatum`       |`ligature` `#`
|:-:              |:-:                |:-:
| ![punctum]    | ![inclinatum]   | ![ligature]

---
# Classification Specifications
Each specification will explain in detail the process for naming, and in some cases, the specific classifier grouping settings that should be used during automatic classification.

An important note to remember:  
**Regardless of spec, every glyph variation must receive a unique class name**

### Split Component
This requires the user to split all *complex glyphs* into *simple glyphs* and classify them as singular *neume components*. This can be done inside a workflow by running an image of neumes sequentially through the rodan jobs `cc_analysis` and [`Diagonal Neume Slicing`](https://github.com/DDMAL/diagonal-neume-slicing).

For example, if presented with a **torculus resupinus**, the glyph would be split into 3 *simple glyphs*, classified as 2 punctums and a ligature 2nd as shown below.

| Initial Glyph           | After Splitting       | Classification                                        |
|:-----------------------:|:---------------------:|:-----------------------------------------------------:|
|![e_torculus_resupinus_s]|![p1_s] ![p2_s] ![p3_s]|*neume.punctum,<br>neume.ligature2,<br>neume.punctum<br>*|

After classification, the lists of *simple glyphs* are automatically regrouped into **neumes** based on their relative closeness, and on heuristic observations about `ligature` and `inclinatum` *neume components*. For example, ligatures tend to always attach to any glyph on its immediate right, and inclinatums to any on its left.

The benefits to this approach are:
* The bounding box of each component is isolated and thus *neume components* within a neume can be more accurately positioned

* Any neume shape composed of only *neume components* can be classified without any complete examples

* The automatic classifier is far faster when no grouping is necessary

### Non-Split Component
This second approach attempts to classify both *simple glyphs* and *complex glyphs* without any pre-classification splitting or grouping. By separating every *neume component* within a *complex glyph* by a contour and interval marking [`CI`](#non-split-component-based), *complex glyphs* can be expressed as a combinations of *neume components*.

To reiterate, only connected components will be classified as a series of *neume components*; glyphs that do not touch but are within the same neume are NOT grouped and classified as separate. The automatic grouping post-process will regroup neumes in a post classifier process.

| Initial Glyph  | Classification
| :------------: | :------------: |
|![e_torculus_resupinus_ns]|*neume.punctum.u2.<br>ligature2.u2.punctum*|
| ![e_climacus_ns] | *neume.punctum,<br>neume.inclinatum,<br>neume.inclinatum*|

There are a few trade-offs between this and the previous approach:
* Mis-spliting or mis-grouping of glyphs will no longer occur, although the list of glyphs to match will be significantly larger

* The individual bounding box of each *neume component* must be interpreted from the contour of each piece within the overall bounding box, instead of being precise if split

* Assuming correct classification, the contoured pitches of *complex glyphs* will always be perfect in relation to the first pitch

* Runtime will be must faster


### Neume
| Punctum     | Clivis     | Pes     | Scandicus     | Climacus     | Torculus      | Porrectus      |
|:-----------:|:----------:|:-------:|:-------------:|:------------:|:-------------:|:--------------:|
| ![punctum]| ![clivis]| ![pes]| ![scandicus]| ![climacus]| ![torculus] | ![porrectus] |

The Neume based spec requires neumes be fully grouped based on similarity to a finite list of neume shapes. Then the complete neume is classified uniquely based on its specific variation. The primary encoding schema for this is neume component based, leading to a unique class for every possible configuration of *neume components*.  

It is important to note that no grouping post-process should be run, as the assumption is all classified neume glyphs are complete. As a result, many neume cases will appear to encode exactly like the previous `Non-Split Component` method.


| Initial Glyph  | Classification
| :------------: | :------------: |
|![e_torculus_resupinus_n]|*neume.punctum.u2.<br>ligature2.u2.punctum*|
| ![e_climacus_n] | *neume.punctum.d2.<br>inclinatum.d2.inclinatum*|


<!-- ### Neume Encoding
The Neume Encoding is classification based on similarity to a finite list of neume shapes. Each neume shape has its own syntax based upon pitch intervals, modifiers, and sometimes appearance. Most class names contain placeholders that will be interpreted from characteristics of the neume, as explained below.

|  |  |
| :-:    | :-          |
| `@`    | A visual distinguishment expressed as a letter (`a`, `b`)  |
| `#`    | An interval between two pitches expressed as a number (`2`, `4`, `6`) |
| `CI`   | A contour and interval between two pitches expressed as a letter and number <br> *(`u` - up, `d` - down, `s` - same)*, note that `s` must always be followed by `1` <br> i.e. `d2`, `u5`, `s1`

The general syntax for the neume based spec is `neume.shape.@.modifier.CI.CI. ...`

#### Neume Modifiers

Neume modifiers are a way to slightly deviate from a basic neume shape. The modifier type is encoded after the initial neume shape and appearance, but before any intervalic information *(see above)*. Only one modifier can be used at a time. Modifiers cannot be used with punctums or compound neumes.  
*When any modifier is being used, all intervals `#` must specify their contour as well as their interval `CI`.*

**Flexus**  
The flexus modifier allows the addition of one descending pitch following the neume. This is most common following a scandicus or porrectus neume.

**Resupinus**  
The resupinus modifier allows the addition of one pitch following the neume. This is most common following a climacus or torculus.

**Subpunctis**  
The subpunctis modifier allows the addition of two or more descending inclinatums following the neume. This is most common following a  pes, scandicus, or porrectus.

### Neume Shapes

Each neume shape below lists the general naming syntax alongside its most common modifiers, in addition to a couple of examples.

#### `neume.punctum`

The punctum is the simplest form of neume, composed of only a single pitch. Its encoding reflects this simplicity.

| Glyph | Class |
|:-:    | :-:   |
| ![p_pun] | `neume.punctum` |

#### `neume.clivis.#`

A clivis is a series of two descending pitches.

| Glyph | Class |
|:-:    | :-:   |
| ![p_cli] | `neume.clivis.2` |

#### `neume.pes.@.#`

A pes is a series of two ascending pitches. Its appearance (`@`) depends on whether the high pitch is to the right of the low pitch (`a`), or whether the high pitch is shown directly above the low pitch (`b`).

* ***Subpunctis*** - `neume.pes.@.subpunctis.CI.CI.CI`

| Glyph | Class |   | Glyph | Class |
|:-:    | :-:   |:-:| :-:   | :-:   |
| ![p_pes_a] | `neume.pes.a.2` | | ![p_pes_sa] | `neume.pes.a.subpunctis.u2.d2.d2` |
| ![p_pes_b] | `neume.pes.b.3` | | ![p_pes_sb] | `neume.pes.b.subpunctis.u3.d3.d2` |

#### `neume.scandicus.#.#`

A scandicus is a series of three or more ascending pitches.

  * ***Flexus*** - `neume.scandicus.flexus.CI.CI.CI`
  * ***Subpunctis*** - `neume.scandicus.subpunctis.CI.CI.CI.CI`

| Glyph | Class |   | Glyph | Class |
|:-:    | :-:   |:-:| :-:   | :-:   |
| ![p_sca_1] | `neume.scandicus.2.2` | | ![p_sca_f1] | `neume.scandicus.flexus.u2.u2.d2` |
| ![p_sca_2] | `neume.scandicus.2.3` | | ![p_sca_f2] | `neume.scandicus.flexus.u2.u3.d4` |
| ![p_sca_s] | `neume.scandicus.subpunctis.u3.u2.d2.d2` |

#### `neume.climacus.#.#`

A climacus is a series of three or more descending pitches.

  * ***Resupinas*** - `neume.climacus.resupinus.CI.CI.CI`

| Glyph | Class |   | Glyph | Class
|:-:    | :-:   |:-:| :-:   | :-:
| ![p_clim_1] | `neume.climacus.3.2` | | ![p_clim_r1] | `neume.climacus.resupinus.d2.d2.u2` |
|![p_clim_2] | `neume.climacus.2.2.2` |
#### `neume.torculus.#.#`

A torculus is an ascending pitch followed by a descending pitch. When used with the resupinus modifier, its appearance (`@`) is determined by whether a ligature is formed (`b`), or whether only punctums are notated (`a`).

* ***Resupinas*** - `neume.torculus.@.resupinus.CI.CI.CI`


| Glyph | Class |   | Glyph | Class
|:-:    | :-:   |:-:| :-:   | :-:
| ![p_tor_1] | `neume.torculus.2.2` |  | ![p_tor_ra]| `neume.torculus.resupinus.a.u2.d4.u2`|
| ![p_tor_2] | `neume.torculus.2.3` | | ![p_tor_rb] | `neume.torculus.resupinus.b.u2.d3.u2` |

#### `neume.porrectus.@.#.#`

A torculus is an ascending pitch followed by a descending pitch. Its appearance (`@`) is determined by whether a ligature is formed (`a`), or whether only punctums are notated (`b`).

* ***Flexus*** - `neume.porrectus.@.flexus.CI.CI.CI`

| Glyph | Class |   | Glyph | Class
|:-:    | :-:   |:-:| :-:   | :-:
| ![p_por_a] | `neume.porrectus.a.3.3` | | ![p_por_fa] | `neume.porrectus.a.flexus.d3.u2.d2` |
| ![p_por_b] | `neume.porrectus.b.2.2` | |

#### `neume.pressus.@.#`

A pressus is a repeated pitch followed by a descending pitch. Its appearance (`@`) is determined by whether the final pitch is a punctum (`a`), or an inclinatum (`b`).

| Glyph | Class |   | Glyph | Class
|:-:    | :-:   |:-:| :-:   | :-:
| ![p_pre_a] | `neume.pressus.a.2` | | ![p_pre_b] | `neume.pressus.b.2` |

### Compound Neumes

A compound neume covers any situation in which a neume doesn't fully resemble any of the previous shapes. Oftentimes this is used to represent combinations of connected glyph shapes, or very long series of pitches.

This case is generalized to include only a list of `CI`'s, and as a result, no modifiers or visual information can be encoded in its class name. The general syntax is `neume.compound.CI.CI. ...`

| Glyph | Class |   | Glyph | Class
|:-:    | :-:   |:-:| :-:   | :-:
| ![p_com_1] | `neume.compound.u2.d2.u2.u2.d2` | | ![p_com_2] | `neume.compound.d3.u2.u2` |
| ![p_com_3] | `neume.compound.d2.u2.u2.d4.u2` | | ![p_com_4] | `neume.compound.u2.d2.d2.d2.u2` | -->

---

## Post-Classifier Grouping

Whenever using the `split/non-split component` method, the classifier will output incomplete neume glyphs, like inclinatums, which are in reality part of a larger neume group. To compensate for this, a post-classifier grouping method is run during MEI generation. This groups certain classified glyphs based on:
* proximity to another neume,   
  *This distance is expressed as a proportion of the average punctum width in the settings*

* heuristic observations about general neume patterns
  * inclinatums are always connected to whatever is on its left
  * ligatures are always connected whichever neume is on its right

**Note:** This post-classifier grouping should be disabled when using the `neume` spec, even though it normally doesn't falsely group neume components.
___

## Syntax Cheat Sheet
The following naming formulas demonstrate how to properly name neumes in the interactive classifier for each spec. Keywords used in these formulas that should be replaced with the proper context specific information as explained below. Each colored outline refers to a glyph grouping, multiple colors implying multiple split glyphs.

##### Split Component Based
*neume.`component` `#`*  

|||
|:-:          | :- |
| `component` | name for this *simple glyph*        |
| `#`         | pitch interval (only in ligatures)


| Examples      |              |   | Examples |   |
|:-------------:|:------------:|:-:| :-:      |:-:|
|![e_punctum_s]|*neume.punctum*| |![e_climacusl_s]| *neume.punctum, neume.punctum,<br>neume.punctum* |
|![e_torculus_s]|*neume.punctum, neume.punctum,<br>neume.punctum*| |![e_porrectus_s]| *neume.ligature3, neume.punctum* |
|![e_complex_s]|*neume.punctum, neume.punctum,<br>neume.ligature4, neume.punctum,<br> neume.punctum*| |![e_weird_s]| *neume.punctum,<br>neume.punctum,<br>neume.punctum,<br>neume.punctum*



##### Non-Split Component Based
_neume.`component` `#` . `CI` . `component` `#` . `CI`_  
This can extend to include many components

|||
|:-:          | :- |
| `component` | name for this piece of the neume        |
| `#`         | interval (for ligatures)
| `CI`         | pitch shift for next component (u - up, d - down, s - same)<br>i.e. u2, d5, s1


| Examples      |              |   | Examples |   |
|:-------------:|:------------:|:-:| :-:      |:-:|
|![e_punctum_ns]       |*neume.punctum* | |![e_climacusl_ns]      |<br> *neume.punctum.d2.punctum.d2.punctum*|
|![e_torculus_ns]      |*neume.punctum,<br>neume.punctum.d2.punctum*| |![e_porrectus_ns]     |*neume.ligature3.u2.punctum*|
|![e_complex_ns]       |*neume.punctum.u2.punctum,<br>neume.ligature4.u2.punctum.d2.punctum* | |![e_weird_ns]| *neume.punctum.u2.punctum.d2.punctum,<br>neume.punctum*

##### Neume Based
_neume.`component` `#` . `CI` . `component` `#` . `CI`_  
This can extend to include many components

|||
|:-:          | :- |
| `component` | name for this piece of the neume        |
| `#`         | interval (for ligatures)
| `CI`         | pitch shift for next component (u - up, d - down, s - same)<br>i.e. u2, d5, s1


| Examples      |              |   | Examples |   |
|:-------------:|:------------:|:-:| :-:      |:-:|
|![e_punctum_n]       |*neume.punctum* | |![e_climacusl_n]      | <br>*neume.punctum.d2.inclinatum.d2.inclinatum*|
|![e_torculus_n]      |*neume.punctum.u3.punctum.d2.punctum*| |![e_porrectus_n]     |*neume.ligature3.u2.punctum*|
|![e_complex_n]       |*neume.punctum.u2.punctum.u3.<br>ligature4.u2.punctum.d2.punctum* | |![e_weird_n]| *neume.punctum.u2.punctum.d2.punctum.s1.punctum*


<!-- images -->

<!-- clean neumes -->
<!-- primitive neumes -->
[punctum]: images/clean_neumes/punctum.png
[inclinatum]: images/clean_neumes/inclinatum.png
[ligature]: images/clean_neumes/ligature.png

<!-- complex neumes -->
[clivis]: images/clean_neumes/clivis.png
[pes]: images/clean_neumes/pes.png
[scandicus]: images/clean_neumes/scandicus.png
[climacus]: images/clean_neumes/climacus.png
[torculus]: images/clean_neumes/torculus.png
[porrectus]: images/clean_neumes/porrectus.png


<!-- dirty neumes -->
[p_pun]: images/page_neumes/punctum.png
[p_cli]: images/page_neumes/clivis.png
[p_pes_a]: images/page_neumes/pes.a.png
[p_pes_b]: images/page_neumes/pes.b.png
[p_pes_sa]: images/page_neumes/pes_sub.a.png
[p_pes_sb]: images/page_neumes/pes_sub.b.png

[p_sca_1]: images/page_neumes/scandicus1.png
[p_sca_2]: images/page_neumes/scandicus2.png
[p_sca_f1]: images/page_neumes/scandicus_flexus1.png
[p_sca_f2]: images/page_neumes/scandicus_flexus2.png
[p_sca_s]: images/page_neumes/scandicus_sub.png

[p_clim_1]: images/page_neumes/climacus1.png
[p_clim_2]: images/page_neumes/climacus2.png
[p_clim_r1]: images/page_neumes/climacus_resupinus1.png


[p_tor_1]: images/page_neumes/torculus1.png
[p_tor_2]: images/page_neumes/torculus2.png
[p_tor_ra]: images/page_neumes/torculus_resupinus.a.png
[p_tor_rb]: images/page_neumes/torculus_resupinus.b.png

[p_por_a]:images/page_neumes/porrectus.a.png
[p_por_b]: images/page_neumes/porrectus.b.png
[p_por_fa]: images/page_neumes/porrectus_flexus.a.png

[p_pre_a]: images/page_neumes/pressus.a.png
[p_pre_b]: images/page_neumes/pressus.b.png

[p_clivis]: images/page_neumes/clivis.png

[p_com_1]: images/page_neumes/compound1.png
[p_com_2]: images/page_neumes/compound2.png
[p_com_3]: images/page_neumes/compound3.png
[p_com_4]: images/page_neumes/compound4.png

<!-- examples -->

<!-- Split -->
[e_torculus_resupinus_s]: images/examples/split/torculus.resupinus.png
[p1_s]: images/examples/split/torculus.resupinus.1.png
[p2_s]: images/examples/split/torculus.resupinus.2.png
[p3_s]: images/examples/split/torculus.resupinus.3.png

[e_punctum_s]: images/examples/split/punctum.png
[e_climacusl_s]: images/examples/split/climacus_long.png
[e_torculus_s]: images/examples/split/torculus.3.2.png
[e_porrectus_s]: images/examples/split/porrectus.3.2.png
[e_complex_s]: images/examples/split/complex.png
[e_weird_s]: images/examples/split/weird.png

<!-- NonSplit -->
[e_torculus_resupinus_ns]: images/examples/nonsplit/torculus.resupinus.png
[e_climacus_ns]: images/examples/nonsplit/climacus.2.2.png

[e_punctum_ns]: images/examples/nonsplit/punctum.png
[e_climacusl_ns]: images/examples/nonsplit/climacus_long.png
[e_torculus_ns]: images/examples/nonsplit/torculus.3.2.png
[e_porrectus_ns]: images/examples/nonsplit/porrectus.3.2.png
[e_complex_ns]: images/examples/nonsplit/complex.png
[e_weird_ns]: images/examples/nonsplit/weird.png

<!-- Neume -->
[e_torculus_resupinus_n]: images/examples/neume/torculus.resupinus.png
[e_climacusl_n]: images/examples/neume/climacus_long.png
[p1_n]: images/examples/neume/torculus.resupinus.1.png
[p2_n]: images/examples/neume/torculus.resupinus.2.png
[p3_n]: images/examples/neume/torculus.resupinus.3.png
[e_climacus_n]: images/examples/neume/climacus.2.2.png

[e_punctum_n]: images/examples/neume/punctum.png
[e_torculus_n]: images/examples/neume/torculus.3.2.png
[e_porrectus_n]: images/examples/neume/porrectus.3.2.png
[e_complex_n]: images/examples/neume/complex.png
[e_weird_n]: images/examples/neume/weird.png
