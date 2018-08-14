`JSOMR` adds one Rodan job

---

## JSOMR to MEI
Given a JSOMR file that contains `glyphs`, `page` and `staves`, generates and outputs a valid [MEI](http://music-encoding.org/) file. This file can then be viewed and edited in a tool like [Neon](https://github.com/DDMAL/Neon2).

### Inputs
**JSOMR** - a [`JSOMR`](https://github.com/DDMAL/JSOMR2MEI/wiki/JSOMR) file that contains `glyphs`, `page` and `staves`\

### Outputs
**MEI** - a [MEI](http://music-encoding.org/) file\
This file is generated according to the [MEI 4.0](http://music-encoding.org/guidelines/dev/content/) specifications for Neume Notation.

### Settings
**Classifcation Spec** -  the [classification spec](neume-classification-specification)\
This informs how to correctly translate neume classes into its corresponding MEI tags, including information like relative pitches, multi-pitch neumes, and positioning. It is recommended to always use `Component Based` when possible.


|  Type   | Options | Default |
|:-------:|:-------:|:-------:|
| Choice |[[`Complex Neumes`](ClassifierSpecs#Complex), [`Neume Components`](ClassifierSpecs#Components), [`Neume Mappings`](ClassifierSpecs#Mappings)]| [`Neume Components`](ClassifierSpecs#Components)|
