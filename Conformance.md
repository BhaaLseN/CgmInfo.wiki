## Legend
- **B**: Binary encoding (ISO/IEC 8632-3:1999)
- **T**: Text encoding (ISO/IEC 8632-4:1999)
- **Y**: Yes (element is fully supported)
- **N**: No (element is not supported at all)
- **P**: Partial (element is partially supported, refer to the Comments column for a description)
- **-**: Not applicable (element has no relevance in this context)

## Delimiter elements (B: Element Class 0)

| |B|T|Comments|
|---|---|---|---|
|no-op|P|-|Automatically skipped in binary encoding|
|```BEGIN METAFILE```|Y|Y||
|```END METAFILE```|Y|Y||
|```BEGIN PICTURE```|Y|Y||
|```BEGIN PICTURE BODY```|Y|Y||
|```END PICTURE```|Y|Y||
|```BEGIN SEGMENT```|Y|Y||
|```END SEGMENT```|Y|Y||
|```BEGIN FIGURE```|Y|Y||
|```END FIGURE```|Y|Y||
|```BEGIN PROTECTION REGION```|Y|Y||
|```END PROTECTION REGION```|Y|Y||
|```BEGIN COMPOUND LINE```|Y|Y||
|```END COMPOUND LINE```|Y|Y||
|```BEGIN COMPOUND TEXT PATH```|Y|Y||
|```END COMPOUND TEXT PATH```|Y|Y||
|```BEGIN TILE ARRAY```|Y|Y||
|```END TILE ARRAY```|Y|Y||
|```BEGIN APPLICATION STRUCTURE```|Y|Y||
|```BEGIN APPLICATION STRUCTURE BODY```|Y|Y||
|```END APPLICATION STRUCTURE```|Y|Y||

## Metafile Descriptor elements (B: Element Class 1)

| |B|T|Comments|
|---|---|---|---|
|```METAFILE VERSION```|Y|Y||
|```METAFILE DESCRIPTION```|Y|Y||
|```VDC TYPE```|Y|Y||
|```INTEGER PRECISION```|Y|Y||
|```REAL PRECISION```|Y|Y||
|```INDEX PRECISION```|Y|Y||
|```COLOUR PRECISION```|Y|Y||
|```COLOUR INDEX PRECISION```|Y|Y||
|```MAXIMUM COLOUR INDEX```|Y|Y||
|```COLOUR VALUE EXTENT```|Y|Y|Notes see ```COLOUR MODEL```|
|```METAFILE ELEMENT LIST```|Y|Y|Only pseudo-class -1 names are expanded, others are left as ```"Class x, Id y"```|
|```METAFILE DEFAULTS REPLACEMENT```|N|N||
|```FONT LIST```|Y|Y||
|```CHARACTER SET LIST```|Y|Y||
|```CHARACTER CODING ANNOUNCER```|Y|Y||
|```NAME PRECISION```|Y|Y||
|```MAXIMUM VDC EXTENT```|Y|Y||
|```SEGMENT PRIORITY EXTENT```|N|N||
|```COLOUR MODEL```|Y|Y|Supports only 1..5, values >5 are registered with the ISO-IR and currently not handled as such|
|```COLOUR CALIBRATION```|N|N||
|```FONT PROPERTIES```|N|N||
|```GLYPH MAPPING```|N|N||
|```SYMBOL LIBRARY LIST```|N|N||
|```PICTURE DIRECTORY```|N|N||

## Picture Descriptor elements (B: Element Class 2)

| |B|T|Comments|
|---|---|---|---|
|```SCALING MODE```|Y|Y||
|```COLOUR SELECTION MODE```|Y|Y||
|```LINE WIDTH SPECIFICATION MODE```|Y|Y||
|```MARKER SIZE SPECIFICATION MODE```|Y|Y||
|```EDGE WIDTH SPECIFICATION MODE```|Y|Y||
|```VDC EXTENT```|Y|Y||
|```BACKGROUND COLOUR```|Y|Y||
|```DEVICE VIEWPORT```|Y|Y||
|```DEVICE VIEWPORT SPECIFICATION MODE```|Y|Y||
|```DEVICE VIEWPORT MAPPING```|N|N||
|```LINE REPRESENTATION```|N|N||
|```MARKER REPRESENTATION```|N|N||
|```TEXT REPRESENTATION```|N|N||
|```FILL REPRESENTATION```|N|N||
|```EDGE REPRESENTATION```|N|N||
|```INTERIOR STYLE SPECIFICATION MODE```|Y|Y||
|```LINE AND EDGE TYPE DEFINITION```|Y|Y||
|```HATCH STYLE DEFINITION```|Y|Y||
|```GEOMETRIC PATTERN DEFINITION```|Y|Y||
|```APPLICATION STRUCTURE DIRECTORY```|N|N||

## References
- [ISO/IEC 9973 Items Register](http://isotc.iso.org/livelink/livelink/fetch/-8916524/8916549/8916590/6208440/iso_items_register.html?nodeid=7395736&vernum=-2)