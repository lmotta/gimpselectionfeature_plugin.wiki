  # Welcome to the Gimp Selection Feature plugin homepage!

Gimp Selection Feature plugin was developed by Luiz Motta from [IBAMA](https://www.ibama.gov.br/)![mask overview](https://www.ibama.gov.br/images/Logo_Ibama_2018_site_77x76.png)(Brazilian Institute of Environment and Renewable Natural Resources).

That tool is designed for adding selected area in [GIMP](https://www.gimp.org/) how a feature in polygon layer.

The GIMP have good tools to select regions in a image, how:
* [Select Contiguous Regions (the Magic Wand)](https://docs.gimp.org/en/gimp-tool-fuzzy-select.html);
* [Select Shapes from Image (Intelligent Scissors) and](https://docs.gimp.org/en/gimp-tool-iscissors.html)
* [Foreground Select](https://docs.gimp.org/en/gimp-tool-foreground-select.html)


**The plugin is a panel tool**




![mark panel](https://drive.google.com/uc?id=15fMyX4eySBRQjDysbbMYSAIq23SvvgF3)



![panel](https://drive.google.com/uc?id=1rPdHvhHewzd0WD9ydio-hBytUp-cTWfQ)

* The plugin send the screenshot of map canvas to GIMP(QGIS->GIMP Send Image).
The screenshot will have only the visible layers, being them, rasters and gimp_selection(polygons)

* In the GIMP will be made the selection of regions.

* The regions made in GIMP will be fetch how features(GIMP->QGIS Get features).
The geometries fetched can be setting with some parameters.
  * Annotation: Fill this value how attribute of layer.
  * Remove area: Removes regions with a certain amount of pixels.
  * Remove vertex: Remove vertices with a minimum of azimuth's degrees of its neighbours.
  * Smooth: [Smooths a geometry by rounding off corners using the Chaikin algorithm](https://qgis.org/api/classQgsGeometry.html#aeeb87ca00241a6e4e8ca7a168c30e8be)

* The last fetch can be remove(GIMP->QGIS Remove last features)

* For do the communicate between QGIS with GIMP,  send image and fetch the features, is necessary run the plugin in GIMP.


![run plugin](https://drive.google.com/uc?id=1bxHQJqrkOLJIRzDe76IVuf9qZVEBzp5n)

![message plugin](https://drive.google.com/uc?id=1xpQvMKWsf433f_-w-XG8kHk9JC0iIDwh)

* Tested with GIMP 2.10.8

* Video


[![video](http://img.youtube.com/vi/Su9bidbhIlc/0.jpg)](http://www.youtube.com/watch?v=Su9bidbhIlc)
