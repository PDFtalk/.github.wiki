<h1> State of the implementation </h1>

For an overview, the implementation status is commented here following the structure of the PDF specification.

Although many pieces are not implemented, the base machinery is fully functional. Most of the missing features are not frequently used. If you need them, it is rather easy to implement them with the PDF specification and all the examples in the library. 

## Chapter 7: Syntax

| Chapter | Topic | Status |
| --- | --- | --- |
| 7.3 | Object | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.4 | Filters |  |
| 7.4.2 | ASCIIHexDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.4.3 | ASCII85Decode | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.4.4 | LZWDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> partly implemented (using zlib), no tests |
| 7.4.4 | FlateDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented (using zlib) with tests |
| 7.4.5 | RunLengthDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.4.6 | CCITTFaxDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.4.7 | JBIG2Decode | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.4.8 | DCTDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.4.9 | JPXDecode | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.4.10 | Crypt | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.5 | File Structure | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.6 | Encryption | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented, encrypted strings are recognized |
| 7.7 | Document Structure | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.8 | Content Streams and Resources | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.9 | Common Data Structures | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.10 | Functions | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> fully implemented with tests |
| 7.11 | File Specifications | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 7.12 | Extensions Dictionary | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 8: Graphics

| Chapter | Topic | Status |
| --- | --- | --- |
| 8.1 - 8.5| Graphics Operators | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> Ongoing work. Operators are implemented and the Graphics State is modeled |
| 8.6 | Colour spaces | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> All colour spaces are recognized, but only DeviceGray, DeviceCMYK, and DeviceRGB are usable with a renderer |
| 8.7 | Patterns |  |
| 8.7.3 | Tiling Patterns | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 8.7.4 | Shading Patterns | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 8.8 | External Objects | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 8.9 | Images | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented with tests, except for inline images |
| 8.10 | Form XObjects |  |
| 8.10.3 | Group XObjects | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented as needed for transparency |
| 8.10.4 | Reference XObjects | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 8.11 | Optional Content | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 9: Text

| Chapter | Topic | Status |
| --- | --- | --- |
| 9.2 - 9.4 | Text Operators and Objects | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 9.6 | Simple Fonts | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> implemented for Type-1 and OpenType(PS), not TrueType, not OpenType(TT) |
| 9.7 | Composite Fonts | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 9.8 | Font Descriptors | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> implemented for simple fonts |
| 9.9 | Embedded Font Programs | <img src="https://craftypixels.com/placeholder-image/40x15/ffff99/ffff99"> implemented for Type-1 and OpenType(PS), not TrueType, not OpenType(TT) |
| 9.10 | Extraction of Text Content | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 10: Rendering

| Chapter | Topic | Status |
| --- | --- | --- |
| 10.2 | CIE-Based Colour to Device Colour | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 10.3 | Conversions among Device Colour Spaces | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 10.4 | Transfer Functions | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 10.5 | Halftones | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 10.6 | Scan Conversion Details | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 11: Transparency

| Chapter | Topic | Status |
| --- | --- | --- |
| 11.6 | Specifying Transparency in PDF | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |

## Chapter 12: Interactive Features

| Chapter | Topic | Status |
| --- | --- | --- |
| 12.2 | Viewer Preferences | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 12.3 | Document-Level Navigation | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented (support for Destinations and Outlines) |
| 12.4 | Page-Level Navigation | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 12.5 | Annotations | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 12.6 | Actions | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 12.7 | Interactive Forms | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 12.8 | Digital Signatures | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 12.9 | Measurements Properties | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 12.10 | Document Requirements | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 13: Multimedia Features

| Chapter | Topic | Status |
| --- | --- | --- |
| 13.2 | Multimedia | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 13.3 | Sounds | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 13.4 | Movies | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 13.5 | Alternate Presentations | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 13.6 | 3D Artwork | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |

## Chapter 14: Document Interchange

| Chapter | Topic | Status |
| --- | --- | --- |
| 14.2 | Procedure Sets | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 14.3 | Metadata | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.4 | File Identifiers | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 14.5 | Page-Piece Dictionaries | <img src="https://craftypixels.com/placeholder-image/40x15/ccffcc/ccffcc"> implemented |
| 14.6 | Marked Content | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.7 | Logical Structure | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.8 | Tagged PDF | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.9 | Accessibility Support | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.10 | Web Capture | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |
| 14.11 | Prepress Support | <img src="https://craftypixels.com/placeholder-image/40x15/ffcccc/ffcccc"> not implemented |