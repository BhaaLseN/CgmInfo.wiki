This list specifies which elements of ISO/IEC 8632:1999 are currently read (and, if necessary, interpreted) by ```CgmInfo```.
Actual usage of those elements is up to the given application and not documented here (unless part of a non-informational/sample application)

### Legend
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
|```METAFILE DEFAULTS REPLACEMENT```|Y|Y||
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

## Control elements (B: Element Class 3)

| |B|T|Comments|
|---|---|---|---|
|```VDC INTEGER PRECISION```|Y|Y||
|```VDC REAL PRECISION```|Y|Y||
|```AUXILIARY COLOUR```|Y|Y||
|```TRANSPARENCY```|Y|Y||
|```CLIP RECTANGLE```|Y|Y||
|```CLIP INDICATOR```|Y|Y||
|```LINE CLIPPING MODE```|Y|Y||
|```MARKER CLIPPING MODE```|Y|Y||
|```EDGE CLIPPING MODE```|Y|Y||
|```NEW REGION```|Y|Y||
|```SAVE PRIMITIVE CONTEXT```|Y|Y||
|```RESTORE PRIMITIVE CONTEXT  ```|Y|Y||
|```PROTECTION REGION INDICATOR```|Y|Y||
|```GENERALIZED TEXT PATH MODE```|Y|Y||
|```MITRE LIMIT```|Y|Y||
|```TRANSPARENT CELL COLOUR```|Y|Y||

## Graphical Primitive elements (B: Element Class 4)

| |B|T|Comments|
|---|---|---|---|
|```POLYLINE```|Y|Y||
|```DISJOINT POLYLINE```|N|N||
|```POLYMARKER```|N|N||
|```TEXT```|Y|Y||
|```RESTRICTED TEXT```|Y|Y||
|```APPEND TEXT```|Y|Y||
|```POLYGON```|Y|Y||
|```POLYGON SET```|N|N||
|```CELL ARRAY```|N|N||
|```GENERALIZED DRAWING PRIMITIVE```|N|N||
|```RECTANGLE```|Y|Y||
|```CIRCLE```|Y|Y||
|```CIRCULAR ARC 3 POINT```|N|N||
|```CIRCULAR ARC 3 POINT CLOSE```|N|N||
|```CIRCULAR ARC CENTRE```|Y|Y||
|```CIRCULAR ARC CENTRE CLOSE```|N|N||
|```ELLIPSE```|Y|Y||
|```ELLIPTICAL ARC```|Y|Y||
|```ELLIPTICAL ARC CLOSE```|N|N||
|```CIRCULAR ARC CENTRE REVERSED```|N|N||
|```CONNECTING EDGE```|N|N||
|```HYPERBOLIC ARC```|N|N||
|```PARABOLIC ARC```|N|N||
|```NON-UNIFORM B-SPLINE```|N|N||
|```NON-UNIFORM RATIONAL B-SPLINE```|N|N||
|```POLYBEZIER```|N|N||
|```POLYSYMBOL```|N|N||
|```BITONAL TILE```|N|N||
|```TILE```|N|N||

## Attribute elements (B: Element Class 5)

| |B|T|Comments|
|---|---|---|---|
|```LINE BUNDLE INDEX```|Y|Y||
|```LINE TYPE```|Y|Y|Includes index 6-16 from ISO-IR|
|```LINE WIDTH```|Y|Y||
|```LINE COLOUR```|Y|Y||
|```MARKER BUNDLE INDEX```|Y|Y||
|```MARKER TYPE```|Y|Y|Includes index 6-26 from ISO-IR|
|```MARKER SIZE```|Y|Y||
|```MARKER COLOUR```|Y|Y||
|```TEXT BUNDLE INDEX```|Y|Y||
|```TEXT FONT INDEX```|Y|Y||
|```TEXT PRECISION```|Y|Y||
|```CHARACTER EXPANSION FACTOR```|Y|Y||
|```CHARACTER SPACING```|Y|Y||
|```TEXT COLOUR```|Y|Y||
|```CHARACTER HEIGHT```|Y|Y||
|```CHARACTER ORIENTATION```|Y|Y||
|```TEXT PATH```|Y|Y||
|```TEXT ALIGNMENT```|Y|Y||
|```CHARACTER SET INDEX```|Y|Y||
|```ALTERNATE CHARACTER SET INDEX```|Y|Y||
|```FILL BUNDLE INDEX```|Y|Y||
|```INTERIOR STYLE```|Y|Y||
|```FILL COLOUR```|Y|Y||
|```HATCH INDEX```|Y|Y|Includes index 7-19 from ISO-IR|
|```PATTERN INDEX```|Y|Y||
|```EDGE BUNDLE INDEX```|Y|Y||
|```EDGE TYPE```|Y|Y||
|```EDGE WIDTH```|Y|Y||
|```EDGE COLOUR```|Y|Y||
|```EDGE VISIBILITY```|Y|Y||
|```FILL REFERENCE POINT```|Y|Y||
|```PATTERN TABLE```|Y|Y||
|```PATTERN SIZE```|Y|Y||
|```COLOUR TABLE```|Y|Y||
|```ASPECT SOURCE FLAGS```|Y|Y||
|```PICK IDENTIFIER```|Y|Y||
|```LINE CAP```|Y|Y||
|```LINE JOIN```|Y|Y||
|```LINE TYPE CONTINUATION```|Y|Y||
|```LINE TYPE INITIAL OFFSET```|Y|Y||
|```TEXT SCORE TYPE```|N|N||
|```RESTRICTED TEXT TYPE```|Y|Y||
|```INTERPOLATED INTERIOR```|Y|Y||
|```EDGE CAP```|Y|Y||
|```EDGE JOIN```|Y|Y||
|```EDGE TYPE CONTINUATION```|Y|Y||
|```EDGE TYPE INITIAL OFFSET```|Y|Y||
|```SYMBOL LIBRARY INDEX```|N|N|Never seen any file using this. Got any? Contact me, open an issue or throw a PR right away!|
|```SYMBOL COLOUR```|N|N||
|```SYMBOL SIZE```|N|N||
|```SYMBOL ORIENTATION```|N|N||

## Escape elements (B: Element Class 6)

| |B|T|Comments|
|---|---|---|---|
|```ESCAPE```|P|P|Values 1-22 registered with the ISO-IR are recognized by name, but not resolved as structured data. They are returned as `StructuredDataRecord` though.|

## External elements (B: Element Class 7)

| |B|T|Comments|
|---|---|---|---|
|```MESSAGE```|Y|Y||
|```APPLICATION DATA```|Y|Y||

## Segment elements (B: Element Class 8)

| |B|T|Comments|
|---|---|---|---|
|```COPY SEGMENT```|Y|Y||
|```INHERITANCE FILTER```|Y|Y||
|```CLIP INHERITANCE```|Y|Y||
|```SEGMENT TRANSFORMATION```|Y|Y||
|```SEGMENT HIGHLIGHTING```|Y|Y||
|```SEGMENT DISPLAY PRIORITY```|Y|Y||
|```SEGMENT PICK PRIORITY```|Y|Y||

## Application Structure Descriptor elements (B: Element Class 9)

| |B|T|Comments|
|---|---|---|---|
|```APPLICATION STRUCTURE ATTRIBUTE```|P|P|Not all data record types are currently supported.<br/>Binary:<ul><li>```Reserved``` (obviously) returns nothing</li><li>```Bit Stream``` and ```Color List``` are not supported (lack of documentation/samples)</li></ul>Text:<ul><li>```Reserved``` (obviously) returns nothing</li><li>Nested ```Structured Data Record``` are not supported (requires a re-write of the parser)</li><li>```Color Direct```, ```Enumerated```, ```Viewport Coordinate``` and ```Color Component``` are not supported (requires a re-write of the parser)</li><li>```Bit Stream``` and ```Color List``` are not supported (lack of documentation/samples)</ul>|

### References
- [ISO/IEC 9973 Items Register](http://isotc.iso.org/livelink/livelink/fetch/-8916524/8916549/8916590/6208440/iso_items_register.html?nodeid=7395736&vernum=-2)