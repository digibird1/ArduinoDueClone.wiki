# Welcome to the ArduinoDueClone wiki!

## Compiling the Arduino Due Clone using macrofab or other assembly service to compile open source hardware

Preperation steps
* create gerber plotted files not svg
* create drill and pos files with insert forced
* create bom file in board editor.
* position units can be created in in and *1000 to make it in mills
* board corner reference and board outline needs to be edited. 
* use protel file extentions for macrofab to recognise your files.
* when making the board files use auxilary axis.
![board corner and outline edited](https://scontent.fewr1-3.fna.fbcdn.net/v/t31.0-8/19667605_10155377164253815_5835242654904683372_o.jpg?oh=b5e0d50497348807a85bee46a6c1c9d1&oe=59CEF054)

* create the tab seperated list from the position file and turn locations to mills x1000 from in.
https://macrofab.com/help/creating-managing-ordering-pcbs/required-design-files/
* build manufacturers part list and in house macrofab parts list.
* choose smt cristals that 2x the load capacitence is slightly over capacitors attached.adafruit blog
* choose macrofab parts to save assembly cost when possible.
* 0603 components might be avalable from macrofab rather than 0805 machine assembly so smaller is better.
* switch out switch
![xyrs mfpn table](https://scontent.fewr1-3.fna.fbcdn.net/v/t31.0-8/19787332_10155377490213815_3394775592437391508_o.jpg?oh=6c4968bdce47940ade403228dd1ae363&oe=5A0621C4)
* lookup smt package sizes for 805 and 603 ... and fill them in mills 1000th of a inch.
![placement in macrofab](https://scontent.fewr1-3.fna.fbcdn.net/v/t31.0-8/19702710_10155377629973815_5938582308208444952_o.jpg?oh=aff419d1b62a832688d9c10cf732af37&oe=5A05F254)
* test fit placement in macrofab! ... retool