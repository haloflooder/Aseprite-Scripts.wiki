<div align="center">
  <img src="https://i.imgur.com/Ns4BENh.png">
</div>
<div align="center">
  <h5>Script created by Haloflooder. Idea thought up by CopherNeue</h5>
  <h1>Description</h1>
  <p>Pixel Stats is a script that tells you the total amount of pixels for each color (outputs the RGB values) along with the percentage. It could be useful for people who are curious about what colors they are using the most for their artwork.</p>
  <img src="https://i.imgur.com/PlZaZ6t.png">
  <h1>Features</h1>
  <p>
    - Analyzes the image and spits out the data about the pixels!<br>
    - Lists the colors as a color group (red, orange, blue, etc)<br>
    - You also have the ability to analyze part of an image by using the select tool! (But see the  bug section first)
  </p>
  <h1>Limitation</h1>
  <p>This script can only get the stats from the current layer you selected. The API isn't flexible enough for the script to get the stats from the entire image. To get the stats for the entire image, you need to flatten the layers to 1 layer.<p>
  <h1>DISCLAIMER</h1>
  <p><b>DO NOT</b> use this script with an image with lots and lots of colors or <b>LARGE</b> images otherwise you will run the risk of crashing Aseprite. Pixel art should be fine for the most part unless you have more than 1000 colors.<br>
  <b>Save your project before you use the script!</b></p>
  <h1>Bugs</h1>
  <p>Aseprite crashes if the active layer you selected is only partially full. So there needs to be a background in the layer in order for the script to not crash Aseprite. The bug is caused by Aseprite's scripting ability so this issue cannot be fixed until Aseprite fixes the bug.<br>
  The selection feature only works with a single rectangle selection. Wands, polygons, multiple selections, etc won't work since the Aseprite scripting feature is still a WIP.</p></p>
  <h1>Requirements</h1>
  <p>Aseprite version v1.2.9<br>A text editing tool such as Notepad++, Atom, etc. Also, for the sake of your sanity. Don't use Microsoft Notepad.<br>And some effort</p>
  <h1>Installation</h1>
  <p>Instructions on how to install the script is [[on this page|Installing Scripts]]</p>
  <h1>Download</h1>
  <p>Download the script from the <a href="https://github.com/haloflooder/Aseprite-Scripts/releases/tag/v1.0">release page on the github repo</a></p>
  <h1>Updates</h1>
  <h3><a href="https://github.com/haloflooder/Aseprite-Scripts/releases/tag/v1.0">v1.0</a></h3>
  <p>Initial release.<p>
  <h3><a href="https://github.com/haloflooder/Aseprite-Scripts/releases/tag/v1.1">v1.1</a></h1>
  <p>"<a href="https://twitter.com/D0genutt/status/1034591247216898049">Space Drawing</a>" Pixel art by <a href="https://twitter.com/D0genutt">DogeNut</a><br>
  <img src="https://i.imgur.com/oWXzleN.png">
  Added new selection analyzer, grouped color analyzer, and some options in the script. Also optimized some code in the script as well.</p>
</div>