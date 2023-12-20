<h1><img src="https://craftypixels.com/placeholder-image/60x20/ec9704/ec9704"> Using Fonts </h1>

This prints a list of all the loaded fonts. (A slightly modified version is integrated as PDF.Document demo04a_loadedFonts) 

```
page := PDF.Page newInBounds: (0 @ 0 corner: 400 @ 600) colorspace: DeviceRGB new  render: [:renderer |
  renderer textRenderingMode: 0.
  renderer textObjectDo: [
    renderer setFont: #Helvetica size: 18.
    renderer textMatrix: #(1 0 0 1 10 580); showString: 'Font list'.
    Graphics.Fonts.Font loadedFonts keys asSortedCollection do: [:fontSymbol |
      renderer add: (TextPositioningOperator Td operands: #(0 -20)).
      renderer setFont: #Helvetica size: 12.
      renderer showString: fontSymbol asString.
      renderer setFont: fontSymbol size: 12.
      renderer add: (TextPositioningOperator Td operands: #(0 -15)).
      renderer showString: 'The quick brown fox jumps...']]].
page saveAndShowAs: 'loadedFonts.pdf'
```

[demo04a_loadedfonts.pdf](https://github.com/PDFtalk/.github/files/13704662/demo04a_loadedfonts.pdf)
