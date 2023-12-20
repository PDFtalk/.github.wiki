<h1><img src="https://craftypixels.com/placeholder-image/60x20/2f6faf/2f6faf"> CMap </h1>

CMaps (Character Maps) define unidirectional mapping from a code to another. (This should not be confused with the [cmap table](https://learn.microsoft.com/en-us/typography/opentype/spec/cmap) of an OpenType font.)

CMaps provide a very general mechanism which can describe any mappings, including unicode which was developed later. Input codes of variable length (1, 2, 3 or more bytes) can be mapped to characters.

They are part of type-0 fonts defining the mapping from input codes to glyphs in the font. This is used mainly for Asian fonts (Japanese, Chinese, Korean) with thousands of characters. But, since CMaps are so general, some PDF applications use it as default for encoding. Therefore, for PDF text extraction, it is necessary to understand and use CMaps.


A CMap is a [PostScript](https://github.com/PDFtalk/.github/wiki/PostScript) program using operators from the **/CIDInit** ProcSet.

CMaps are used in two ways in PDF (and PostScript): mapping codes in text operators

1. to the glyph to be displayed and
2. to unicode (in the `ToUnicode` attribute of a font)

The official standard CMaps are now hosted at GitHub as [open source project](https://github.com/adobe-type-tools/cmap-resources). Also the mappings from the standard character collections to unicode are available [(Mapping Resources)](https://github.com/adobe-type-tools/mapping-resources-pdf).

## Example

The source of a typical CMap looks like:  
![1_cmap_raw](https://github.com/PDFtalk/.github/assets/60919434/868e7ba8-f039-4746-b58a-6e5dc0e9e46a)

The derived CMap is displayed like this:  
![2_cmap](https://github.com/PDFtalk/.github/assets/60919434/ca944876-637e-4e6b-b6b0-b18b96ac67f5)

## Components

A CMap PostScript program creates a dictionary with all information in the CMap resource category. It can be accessed by its name with:

```
((aPostScript.Interpreter resources at: #CMap) at: aCMapNameSymbol)
```

### General Info



The following keys can be defined:

* **/CMapName**: the name under which the CMap is stored in the CMap resources
* **/CIDSystemInfo**: the character collection (see below); mandatory for CMapType 1 (I think), without meaning for CMapType 2
* **/CMapType**: not clearly defined; 1 for predefined CID maps, 2 for ToUnicode maps
* **/WMode**: Writing direction: 0 for horizontal, 1 for vertical
* **/CMapVersion**, **/UIDOffset**, **/XUID** and others without relevance for me

#### /CIDSystemInfo

A character collection defined by a dictionary with 3 keys: /Registry, /Ordering and /Supplement. 

##### Example:
```
/CIDSystemInfo <</Registry (Adobe) /Ordering (GB1) /Supplement 5>> def
```

**/Registry** is almost always (Adobe). Especially the standard CMaps of PDF are all from that registry.

**/Ordering** is a specific ordering of characters. Besides (Identity), there are only 5 supported ones: (CNS1), (GB1), (Japan1), (Korea1) and (KR).

**/Supplement** is a version number. A higher number adds more characters to the collection at the end. 

### Codespace

The codespace defines the range of possible mappings and the number of bytes used for the mapping.

The UTF-8 encoding codespace as example: 

```
4 begincodespacerange
	<00> <7F>
	<C080> <DFBF>
	<E08080> <EFBFBF>
	<F0808080> <F7BFBFBF>
codespacerange
```

The byte ranges are dimensions. The bytes on each position define the range of possible bytes in that position. If we take the second codespace range <C080>..<DFBF>, it should be read as two ranges: <C0>..<DF> for the first byte and <80>..<BF> for the second. The code <C785> is in that space while <C77F> is not.

A CMap can be defined on the base of another with the operator **/usecmap**. `usecmap` takes the codespace and all the mappings from the referenced CMap and may add more mappings. In this case, the CMap cannot have a codespace definition. This means, that codespaces cannot be enlarged or altered when reusing another CMap.

### Mappings

The mapping information is provided by char and range mappings.

There are **bf**, **cid** and **notdef** mappings. **bf** (base font) maps codes to characters. **cid** and **notdef** map codes to CIDs (Character IDs) used as index of glyphs in a font.

* /bfchar /bfrange
* /cidchar /cidrange
* /notdefchar /notdefrange

Char mappings map one code to another and are written as 2 byte strings.

```
<A63F> <32>
<37> 7346456
```

The **source** (first element) should be a bytestring written in hex notation, while the **destination** (second element) can also be given as integer.

Range mappings consist of 3 elements where the first 2 define a range and the third element is the first destination code.

```
<A63A> <A63F> <32>
<37> <3B> 7346456
```

The first mapping maps a range of 6 codes (<A63A>..<A63F>) to the destination range <32>..<37>.

For **bf** mappings (mapping to characters), the destination can also be a PostScript character name or an array of names for ranges. 

```
beginbfchar
<A63F> <32>
<37> 7346456
<84> /epsilon
endbfchar
beginbfrange
<A63A> <A63F> <32>
<37> <3B> 7346456
<84> <86> [/a /c /mu]
endbfrange
```

## Implementation notes

### Canonical representation

When constructing a CMap object, great care has been taken to derive a canonical form of the CMap. This means that no matter how the original CMap is written, it will always end up with the same minimal CMap.

The following modifications are applied:

* a range mapping with only one code is converted to a char mapping
  ```
  <3F> <3F> <54>
  ==> <3F> <54>
  ```
* adjacent mappings are joined to range mappings
  ```
  <3E> <53>
  <3F> <54>
  ==> <3E> <3F> <53>
  ```
* no duplicate mappings. CMaps allow duplicate mappings which is needed for `usecmap`. The latter mapping wins. This is resolved in the canonical mapping so that no duplications exist.
* the mappings are ordered. This is not strictly prescribed, but recommended by the specifications.

## Monster from the wild

CMaps are not well defined. Therefore, there are some interesting variations of them in the wild. Here is a small selection of some issues.

### Codespace problems

#### Wrong code length

```
%...
1 begincodespacerange
<0000> <FFFF>
endcodespacerange
27 beginbfchar
<20> <0020>
<2E> <002E>
<43> <0043>
<44> <0044>
<45> <0045>
%...
```

Here are single byte mappings in a double byte codespace which is not correct according to the documentation.

This can be seen often. These illegal mappings are collected into the #unmapped variable of a Mappings object.

### Wrong PostScript

On one occasion, I saw a CMap where the PostScript used a non-existing operator (`/find` instead of `/findresource`). See the [exception_handling_example](https://github.com/PDFtalk/.github/wiki/PostScript#exception-handling-example) on the PostScript page.

### Prevent copying

```
%...
1 begincodespacerange
<0000> <FFFF>
endcodespacerange
100 beginbfchar
<0000> <001A>
<0100> <001A>
<0200> <001A>
<0300> <001A>
<0400> <001A>
%...
<4900> <001A>
<4A00> <001A>
<0001> <001A>
<0101> <001A>
<0201> <001A>
<0301> <001A>
<0401> <001A>
%...
```

Here, all codes map to the same character (Substitute character, Ctrl-Z) to prevent extracting the text. Interesting is also the ordering by the second byte, which forced me to redesign the object structure to avoid exponential processing time.

Seen in [The Adobe-CNS1-7 Character Collection (Download)](https://github.com/adobe-type-tools/Adobe-CNS1/raw/master/Adobe-CNS1-7.pdf).

### Char to string mapping

```
%...
/CMapType 2 def
1 begincodespacerange
<00><FF>
endcodespacerange
1 beginbfchar
<24><0009 000d 0020 00a0>
endbfchar
1 beginbfchar
<50><002d 00ad 2010>
endbfchar
50 beginbfrange
<21><21><0050>
%...
```

Two codes (<24> and <50>) are mapped to a string of 2-byte characters. This is defined by the [PDF spec (Download)](https://github.com/PDFtalk/.github/files/13705837/pdf32000_2008.pdf)
in section 9.10.3 “ToUnicode CMaps”. This has not been implemented yet.

Seen in a PDF with the `Producer` “Mac OS X 10.7.1 Quartz PDFContext”.
