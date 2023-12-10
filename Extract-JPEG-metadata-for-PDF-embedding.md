<h1><img src="https://craftypixels.com/placeholder-image/60x20/f05541/f05541"> Extract JPEG metadata for PDF embedding </h1>

To embed a JPEG image in a PDF, some metadata need to be extracted from the image file, so that the following PDF object can be constructed.

The [JPEG specification ITU-T81](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) describes the file format in Appendix B (pages 31ff).

> Marten Feldmann and I wrote the [first prototype in Gemstone Smalltalk](https://schrievkrom.wordpress.com/2023/04/29/gemstone-s-pdftalk-insert-an-image/).

## The PDF Image
```
<<	/Type /XObject
	/Subtype /Image
	
	% meta data from the JPEG:
	/BitsPerComponent 8 	% only 8 is compatible with PDF
	/Height 300 		% up to 0xFFFF
	/Width 300 		% up to 0xFFFF
	/ColorSpace /DeviceRGB 	% or /DeviceGray or /DeviceCMYK
	/ColorTransform 1 	% optional
	
	/Length 51085 		% size of the JPEG file
	/Filter /DCTDecode 	% Keyword for JPEG
>>
stream
(bytes of the JPEG file)
endstream
```

## Commented pseudo code

1. the first 2 bytes should be `0xFFDA` (Start of image (SOI)), otherwise this is no JPEG file

2. the next 2 bytes define a marker code (starting with 0xFF)

3. if the marker code is between `0xFFC0` and `0xFFCF` (except `0xFFC4`, `0xFFC8` and `0xFFCC`) (Start of frame (SOF))
   - skip 2 bytes (size of the marker segment)
   - read next byte as **BitsPerComponent** - it must be 8 for PDF
   - next 2 bytes (big endian) is the **Height** in pixels
   - next 2 bytes is the **Width**
   - next byte is the number of components from which the color space is derived: 
     - 1 -> `/DeviceGray`, 
     - 3 -> `/DeviceRGB` and 
     - 4 -> `/DeviceCMYK`

4. if the marker code is `0xFFEE`
   - skip 2 bytes
   - if the next 5 bytes are `'Adobe'`, skip 6 bytes and take the next byte as **ColorTransform** flag. If the value is 0, forget this attribute; if it is 1 or 2, use **1** as value.
	
5. if the marker is `0xFFDA` (Start of scan (SOS)), you are done. The meta data must occur before.

6. otherwise read the next 2 bytes as length (big endian) of the marker section and skip that amount to the next marker. Continue with 2.
