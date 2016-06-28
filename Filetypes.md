# Filetypes
The following contains any Information I could find in regards to the Structure of the Files used by the Game.

## Filename.bin
Located within the Root Directory of the Game.  
Contains all Files relevant to the Game.
### Header
| Type | Description | Observed Value |
| --- | --- | --- |
| uint16_t | Unknown | 1
| uint16_t | Unknown | 6
| uint16_t | Unknown | 1
| uint16_t | Unknown | 3

Fix Length of 8 Bytes.

### String Offsets
| Type | Description |
| --- | --- |
| uint32_t[] | Offsets

Starting immediately after the Header.  
No Count or Stop-Sequence given. Ends with the Start of the next Block (First Offset).
Offsets are Relative to the End of the Header!

### String Data
Non-Padded Blob of Zero-Terminated C-Strings.


## *.cat
Container File.
### Header
| Type | Description |
| --- | --- |
| uint32_t | Size of Header (bytes) |
| uint32_t[] | Offsets to Subfiles |
