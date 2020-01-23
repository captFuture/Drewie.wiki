![Logo - HexaDrawBot](http://tarantl.com/HexaDrawBot/images/logo.png)

Welcome to the Drewie wiki!

This project is inspired by https://github.com/andywise/drawbot and several other wall hanging drawing robots like http://www.polargraph.co.uk or http://www.makelangelo.com/ The major drawback of all these beautiful machines for me was that you always need a PC to draw something or at least to convert files to Gcode. Thank you for all your work! :D

The HexaDrawbot draws SVG paths which can be drawn directly (be careful, many software programs do not create valid svgs for the HexaDrawBot, it is always a good thing to check the svg code before drawing)
HexadrawBot is recalculating the whole svg to one path and absolute coordinates)
Text has to be converted to paths

INKSCAPE HINTS:
Export with ABSOLUTE path format: Settings > Iput/output > SVG-output...
Ungroup everything and regroup -> all coordinates get recalculated (otherwise there is a translation matrix in the svg which is not interpreted by the drawbot and the artwork is probably at the wrong place and has the wrong size)
Units should always be PIXELS -> the drawbot makes 1px to 1mm

## Rendering Raster Artwork 
https://github.com/captFuture/HexaBotArt

* https://github.com/Scott-Cooper/Drawbot_image_to_gcode_v2 (this is the actual base of my own version which exports svgs in the correct format for the HexaDrawBot )
* https://github.com/evil-mad/stipplegen 
* https://github.com/postspectacular/toxiclibs
* http://www.sojamo.de/libraries/controlP5/
* https://overflower.bleeptrack.de/

Thanks to all people out there doing an excellent job creating, coding and showing off these kinds of drawing machines. This is only my small participation to all this. 