#GXT
Container for Image/Texture Data.

## Header
| Type | Description |
| --- | --- |
| uint32_t | Size of Header (bytes) |
| uint32_t | Resource Counter |
| uint32_t | Container-Size (bytes) |
| uint32_t[] | Resource-Data Offsets |

The Offsets to the Resource-Data Sections follow each other after the Container-Size Value. The remaining Space matches with the specified Resource-Count.  
Offsets are relative to the End of the Header!

## Data
Until the End of the Container there is Blob-Data containing the Images/Textures.  
DDS (DXT1 or DXT5) as the innermost Format seems to be the most common case.