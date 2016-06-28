# TMD
Container for 3D-Model Data.

## Header
This Header is rather complex.  
Fields marked with an Asterix are just some educated guesses but need further investigation.

| Type | Description |
| --- | --- |
| uint32_t | Magic# ("tmd0" / 0x30646D74) |
| uint16_t | Unknown |
| uint16_t | Seems to be a Feature-Level* |
| uint16_t | Unknown |
| uint16_t | Unknown |
| uint16_t | Unknown |
| uint16_t | Unknown |
| float[6] | Bounding Box (min.xyz, max.xyz) |
| uint32_t[2] | BVH Blocks Start and Count * |
| uint32_t[2] | Unkown Blocks Start and Count |
| uint32_t[2] | Unkown Blocks Start and Count |
| uint32_t[2] | Unkown Blocks Start and Count |
| uint32_t[2] | Unkown Blocks Start and Count |
| uint32_t[2] | PolyGroup Blocks Start and Count |
| uint32_t[2] | Face Blocks Start and Count |
| uint32_t[2] | Vertex Blocks Start and Count |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t | Unknown |
| uint32_t[2] | Bone Blocks Start and Count |
| uint32_t[2] | Bone-Hierarchy Blocks Start and Count |
| uint32_t[2] | Texture-Info Blocks Start and Count |
| uint32_t | Blank-Terminator* |



## BVH Block
Block of Data referenced by 'BVH Blocks Start' - 'BVH Blocks Count' Instances.

| Type | Description |
| --- | --- |
| float[6]| Bounding Box (min.xyz, max.xyz) |
| uint32_t | Some sort of Offset (monotonically increasing from one Entry to the next) |
| uint16_t | Seems to be a Feature-Level |
| uint16_t | Unknown |

## Face Block
Block of Data referenced by 'Face Blocks Start' - 'Face Blocks Count' Instances.

| Type | Description |
| --- | --- |
| uint16_t[3]| Vertex Indices representing a Face |

## Face Block
Block of Data referenced by 'Face Blocks Start' - 'Face Blocks Count' Instances.

| Type | Description |
| --- | --- |
| float[3]| Vertex Coordinates |
| uint8_t[4]| Vertex Weights* |
| uint8_t[4]| Bone Indices* |
| int8_t[4]| Vertex Normal |
| int16_t[2]| UV Coordinates (Normalized to 1024)* |
| int16_t[2]| OPTIONAL: If the LSB of the Feature-Level is 0xCF instead of 0xC7 the UV Coordinates are duplicated |