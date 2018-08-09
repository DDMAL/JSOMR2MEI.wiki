A neume classifier specification refers to a specific form for classifying neumes. As of now, these forms include [`Neume Based`](#neume-based), [`Component Based`](#component-based) and [`Neume Mappings`](#neume-mappings).

[`Component Based`](#component-based) classification is recommend for most square-note neume notation.

The following terminology will be used:  
* *glyph* - a binary image or portion of an image stored inside a [Gamera image](https://gamera.informatik.hsnr.de/docs/gamera-docs/image_api.html)
* *connected component* - a type of glyph in which every pixel is fully attached without gaps  
The [`rodan`](https://github.com/DDMAL/Rodan) job `cc_analysis` separates every grouping of black pixels and generates a list of glyphs

* *neume component* - a neume symbol from a set of basic neume symbols `[punctum. inclinatum, ligature]`
* *simple glyph* - a glyph classifiable as a single *neume component*  
* *complex glyph* - a glyph only classifiable as multiple *neume components*

---
## Component Based
|`punctum`        |`inclinatum`       |`ligature`
|:-:              |:-:                |:-:
| ![][punctum]    | ![][inclinatum]   | ![][ligature]  

Neume components are a set of symbols `[punctum. inclinatum, ligature]` from which all neumes can be constructed. Various combinations and orderings of these basic types allows for more complex neume shapes to be built. The **Component Based** spec relies on the modularity of neume components to simplify the classification process. In this spec, there are two primary approaches that can be taken.

### Split
This approach requires the user to split all *complex glyphs* into *simple glyphs* and classify them as *neume components*. This can be done inside a workflow by running an image of neumes sequentially through the rodan jobs `cc_analysis` and [`Diagonal Neume Slicing`](https://github.com/DDMAL/diagonal-neume-slicing).

For example, if presented with a **torculus resupinus**, first the glyph would be split into 3 *simple glyphs*, classified as 2 punctums and a ligature 2nd as shown below.

| Initial Glyph     | After Splitting     | Classification |
| :-------------    | :-------------      | :-------------:|
|![][e_torculus_resupinus]| ![][e_torculus_resupinus1] ![][e_torculus_resupinus2] ![][e_torculus_resupinus3]       | `neume.punctum`<br> `neume.ligature2`<br> `neume.punctum`<br> |

Following classification, the new list of *simple glyphs* are then automatically regrouped based on their relative closeness to each other, and on heuristic grouping rules for `ligature` and `inclinatum` *neume components*.

The benefits to this approach are:
* The bounding box of each component is isolated and thus *neume components* within a neume can be more accurately positioned

* Any complex neume shape composed of only *neume components* can be classified without any examples

* Automatic classification is far faster as no grouping is nesessary


### Non-split
The second approach attempts to classify *complex glyphs* as components without splitting into *simple glyphs*. In this case, by separating every *neume component* within the neume by a contour and interval marking, *complex glyphs* can be expressed as a combinations of *neume components*.

| Initial Glyph     | Classification
| :------------- | :------------- |
|![][e_torculus_resupinus]| `neume.punctum.u2.ligature2.u2.punctum`|

After classification, the *neume component* positions are interpreted from the overall bounding box, and any multi-pitch glyphs are found from the contour interval tags in the name.

This approach should be used only when the first cannot be as it relies on identifying glyphs from much larger sets for which very few examples might exist at all.

---
## Neume Based

---
## Neume Mappings

---
## Neumes at a Glance


| Punctum     | Clivis     | Pes     | Scandicus     | Climacus     | Torculus      | Porrectus      |
|:-----------:|:----------:|:-------:|:-------------:|:------------:|:-------------:|:--------------:|
| ![][punctum]| ![][clivis]| ![][pes]| ![][scandicus]| ![][climacus]| ![][torculus] | ![][porrectus] |

## Syntax Cheat Sheet
The following naming formulas demonstrate how to properly name neumes in the interactive classifier for each spec. Keywords used in these formulas that should be replaced with the proper context specific information as explained below.

##### Split Component Based
*neume.`component` `#`*  

|||
|:-:          | :- |
| `component` | name for this *simple glyph*        |
| `#`         | pitch interval (only in ligatures)


| Examples       |              | |   |   |
|:--------------:|:-------------|-|:-:|:-:|
|![][e_punctum]  | *neume.punctum* | |![][e_porrectus] | *neume.ligature3 <br> neume.punctum* |
|![][e_climacus] | *neume.punctum <br> neume.inclinatum <br> neume.inclinatum* | |![][e_complex]       |*neume.punctum <br> neume.punctum <br> neume.ligature4 <br> neume.punctum  <br> neume.punctum*|
|![][e_torculus] |*neume.punctum<br>neume.punctum <br> neume.punctum*| | | |



##### Connected Component Based
_neume.`component` `#` . `CI` . `component` `#` . `CI`_  
This can extend to include many components

|||
|:-:          | :- |
| `component` | name for this piece of the neume        |
| `#`         | interval (for ligatures)
| `CI`         | pitch shift for next component (u - up, d - down, s - same)<br>i.e. u2, d5, s1


| Examples      |              |
|:-------------:|:-------------|
|![][e_punctum]       |*neume.punctum*
|![][e_climacus]      |*neume.punctum.d2.inclinatum.d2.inclinatum*|
|![][e_torculus]      |*neume.punctum.u3.punctum.d2.punctum*|
|![][e_porrectus]     |*neume.ligature3.u2.punctum*|
|![][e_complex]       |*neume.punctum.u2.punctum.u3.ligature4.u2.punctum.d2.punctum*

<!-- images -->

<!-- primitive neumes -->
[punctum]: images/punctum.png
[inclinatum]: images/inclinatum.png
[ligature]: images/ligature.png

<!-- complex neumes -->
[clivis]: images/clivis.png
[pes]: images/pes.png
[scandicus]: images/scandicus.png
[climacus]: images/climacus.png
[torculus]: images/torculus.png
[porrectus]: images/porrectus.png

<!-- examples -->
[e_punctum]: images/examples/punctum.png
[e_climacus]: images/examples/climacus.2.2.png
[e_climacus_long]: images/examples/climacus_long.png
[e_torculus]: images/examples/torculus.3.2.png
[e_torculus_resupinus]: images/examples/torculus.resupinus.png
[e_porrectus]: images/examples/porrectus.3.2.png

[e_complex]: images/examples/complex.png

[e_torculus_resupinus1]: images/examples/torculus.resupinus.1.png
[e_torculus_resupinus2]: images/examples/torculus.resupinus.2.png
[e_torculus_resupinus3]: images/examples/torculus.resupinus.3.png
