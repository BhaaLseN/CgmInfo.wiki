## Legend
- **B**: Binary encoding (ISO/IEC 8632-3:1999)
- **T**: Text encoding (ISO/IEC 8632-4:1999)
- **Y**: Yes (element is fully supported)
- **N**: No (element is not supported at all)
- **P**: Partial (element is partially supported, refer to the Comments column for a description)
- **-**: Not applicable (element has no relevance in this context)

## Delimiter Elements (B: Element Class 0)

| |B|T|Comments|
|---|---|---|---|
|no-op|P|-|automatically skipped in binary encoding|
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