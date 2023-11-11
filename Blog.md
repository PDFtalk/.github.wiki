# History of the Project
## Version 2.0 of October 2017  
**Name:**   The new name is **PDFtalk**. The first version was called _PDF4Smalltalk_. With the name comes a domain dedicated to the library: [wiki.pdftalk.de](wiki.pdftalk.de).  

**Typing:**   The heart of the "PDF engine is the [typing system](https://wiki.pdftalk.de/doku.php?id=newtyping) which allows the assignment of Smalltalk classes to raw PDF objects. The new version has a redesigned type system where PDF types are properly modeled, independent from the Smalltalk class hierarchy. This allows to rename classes freely (i.e. adding prefixes) without affecting PDF types. Also, boxing of some simple objects like "null" and booleans is not necessary anymore. Instead the existing classes can be declared as PDF types. More on this in the [release notes](https://wiki.pdftalk.de/doku.php?id=releasenotes).  

**[PDFtalk for Gemstone:](https://wiki.pdftalk.de/doku.php?id=pdftalk4gemstone)**   The new release was triggered by a contract to port the library to Gemstone (thanks to HTS and Bob Nemec). A talk about this was held at ESUG 2017: "PDFtalk for Gemstone" (Slides are [here](https://de.slideshare.net/esug/pdftalk-for-gemstone)).  

**[Gemstone Fileout:](https://wiki.pdftalk.de/doku.php?id=gemstonefileout)**   A VisualWorks to Gemsone translation tool. This tool, with project specific code transformation declarations, creates a Gemstone filein. It is used to create the Gemstone PDFtalkLibrary from the Values package and PDFtalk bundle.  
Both new projects are open source with MIT license.

***
  
## Version 1.4.3 of May 2016
Image conversions are faster for non-optimized cases. The fallback pixel-by-pixel conversion was changed: first convert the image to the screen representation and then to PDF (which is optimized).  

There are also some bug fixes concerning fonts and images using multiple filters.  

And for the UI: the [left arrow] in the PDFExplorer tree view now moves the selection to the parent when not opened. To me this is the expected behavior for tree views.  

***

## Version 1.4 of February 2016  
A comprehensive implementation for using Smalltalk images with PDFs was added to the PDF4Smalltalk library (see [Images](https://wiki.pdftalk.de/doku.php?id=images). This overdue feature was realized thanks to the encouragement of [Bob Nemec](http://smalltalk-bob.blogspot.com/), author of Report4PDF, and the generous funding from his employer, the Canadian engineering company [HTS](https://www.hts.com/).  

***

## March 2015
_Gitorius_ is closing down. Therefore I decided to use my own webspace to host the PDF4Smalltalk documentation.

In the last 3 years, nothing much happened except for the occasional bug fix. But recently, I am more active again.

I am working on the ContentStream which, hopefully, leads to higher level objects like texts or graphical elements instead of a stream of graphics operators.

Since the project is on my own server now, I hope that I will program and write a bit more...

***

## May 2012
This project was hosted at _Origo_ until the end of May 2012. The wiki was recreated on _Gitorius_. Other contents were preserved as follows:  
+ The **Blog** was recreated on this wiki at [blog](https://wiki.pdftalk.de/doku.php?id=blog). Until another place is found to host the blog, the old contents are preserved here for reference.  
+ The static **Forum** contents have been reposted on the discussion list and can be viewed in the [archive](https://www.freelists.org/archive/pdf4st).  
+ The **issue tracker** was not used much... so I dropped it with the old contents.

***

## August 2011
Published the first version as open source.

### Finally released  
<sup>(Sat, 2011-08-20)</sup>  
Now it really happened… Phhhh. After 2 years in production, I finally have it out in the open. Last year at ESUG, I showed a bit briefly and was hoping to publish it in a few weeks… 52 weeks is also few, right?

It helped to have a talk about it scheduled at [ESUG](http://www.esug.org/wiki/) on Wednesday. :-)  
After the talk I will put the slides here (the best documentation I have, besides the code).

 The past year, I mainly worked on Fonts which are crutial to PDF - that took a bit longer than hoped. I implemented Type-1 fonts and some windows APIs, but now I connected it to PDF - last minute… Not much tested, but seems to work.

This week was really the last time to clean up, disentagle references, fix bugs and add some demo code.

 I rewrote the user interfaces (PDFExplorer and FontExplorer) abandoning Widgetry for this project (too many unrelated dependencies) - unfortunately. There was a price: 2 features of the original tools were dropped because they couldn't get implemented in the base system.

I think that there are a lot of docs to write - I guess Origo can be a good place for it.

Now I am really curious about the reaction of the community. Will people look at it? Can they use it? Will it be ported to other Smalltalks? What bugs creep up?

Happy hacking,  
`Christian`

***

## February 2011
Started to write documentation at Origo.

***

## February 2009
Started to implement the PDF specification as replacement for the PostScript output module for [smallCharts](https://smallcharts.de/en/smallcharts).