**JSOMR** is a [JSON](http://json-schema.org/) format used as an intermediate format between pitch finding and [MEI](http://music-encoding.org/) generation. Unlike [GameraXML](https://gamera.informatik.hsnr.de/docs/gamera-docs/xml_format.html), JSOMR contains no images, minimizing the amount of encoded information to only [OMR](https://en.wikipedia.org/wiki/Optical_music_recognition) attributes that are necessary to generate the MEI. This also means that if and when MEI versions update, only the translation from JSOMR to MEI requires maintenance.

---

## General Structure
All JSOMR files contain one or several of the following keyword sections.


```
{
    "glyphs": [...],
    "page": {...},
    "staves": [...],
}
```

---
### `glyphs`
An array of glyph properties

Each element contains `glyph` and `pitch` keywords as shown. `glyph` is generated from a GameraXML image, while `pitch` is constructed through the pitch finding process.

The `JSOMR` output of **Heuristic Pitch Finding** will contain this section.

**`glyph` keywords**

| Keyword   | Meaning |
|-----------|---------|
| "bounding_box" | the upper left corner position, width, and height of the box that contains the glyph
| "name"    | class name |
| "state"   | state from classifier (`AUTO`, `MANUAL`, `UNCLASSIFIED`)|

**`pitch` keywords**

| Keyword   | Meaning |
|-----------|---------|
| "clef"    | which clef type determines this glyph's pitch |
| "clef_pos"| on which line is this glyph's clef |
| "note"    | name of pitch |
| "octave"  | octave of pitch |
| "offset"  | ulx of this glyph |
| "staff"   | on which staff is this glyph
| "strt_pos"| on which line/space is this glyph |


```
"glyphs": [
    {
      "glyph": {
        "bounding_box": {
          "ncols": 43
          "nrows": 140,
          "ulx": 741,
          "uly": 599,
        },
        "name": "clef.c"
        "state": "MANUAL",
      },
      "pitch": {
        "clef": "None",
        "clef_pos": "None",
        "note": "None",
        "octave": "None",
        "offset": "741",
        "staff": "1"
        "strt_pos": "3",
      }
    },
    {
      "glyph": {
        "bounding_box": {
          "ncols": 41
          "nrows": 44,
          "ulx": 884,
          "uly": 643,
        },
        "name": "neume.punctum"
        "state": "MANUAL",
      },
      "pitch": {
        "clef": "clef.c",
        "clef_pos": "7",
        "note": "c",
        "octave": "3",
        "offset": "884",
        "staff": "1"
        "strt_pos": "7",
      }
    },
]
```

---

### `page`
Attributes of the original image

The `JSOMR` output of **Miyao Staff Finder** will contain this section.

```
"page": {
    "bounding_box": {
      "ncols": 4414
      "nrows": 6993,
      "ulx": 0,
      "uly": 0,
    },
    "resolution": 0.0
}
```

---

### `staves`
An array of staff properties


The `JSOMR` output of **Staff Processor** will contain this section.

**keywords**

| Keyword   | Meaning |
|-----------|---------|
| "line_positions"  | all points of a line for each line and space in a staff |
| "num_lines"       | number of lines |
| "staff_no"        | which ordered staff is this |

```
"staves": [
    {
      "bounding_box": {
        "nrows": 188,
        "ulx": 754,
        "uly": 603,
        "ncols": 785
      },
      "line_positions": [
        [
          [754,499],
          [755,497],
          [840,497],
          [1050,495],
          [1261,495],
          [1471,497],
          [1539,499]
        ],
        [
          [754,553],
          [755,551],
          [840,551],
          [1050,549],
          [1261,549],
          [1471,551],
          [1539,553]
        ],
        [
          [754,607],
          [755,605],
          [840,605],
          [1050,603],
          [1261,603],
          [1471,605],
          [1539,607]
        ],
        [
          [754,660],
          [755,659],
          [840,659],
          [1050,659],
          [1261,659],
          [1471,659],
          [1539,659]
        ],
        [
          [754,730],
          [755,728],
          [840,728],
          [1050,721],
          [1261,720],
          [1471,719],
          [1539,718]
        ],
        [
          [754,791],
          [755,791],
          [840,790],
          [1050,781],
          [1261,781],
          [1471,781],
          [1539,782]
        ],
        [
          [754,853],
          [755,853],
          [840,852],
          [1050,843],
          [1261,843],
          [1471,843],
          [1539,844]
        ],
        [
          [754,915],
          [755,915],
          [840,914],
          [1050,905],
          [1261,905],
          [1471,905],
          [1539,906]
        ]
      ],
      "num_lines": 4,
      "staff_no": 1
    }
]
```
