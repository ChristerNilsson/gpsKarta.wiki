### Building a new map

* Produce a .png or .bmp file.
* Use measure.coffee to digitize the controls and three refererence points
  * Update measure.coffee, line 10 and 11
  * Change index.html to use measure.js
  * Make the radius same size as the control circles
  * Start digitizing the controls
  * Finish with the three reference points. They should approx form a big 90 degree triangle
  * Use F12 to find the bitmap coordinates
  * Reference points must be found on Google Maps
    * Click on Google Map to find lat and long
    * Swap lat and long 
    * Examples
      * Brotorp House
      * Bergstigen/Klisätravägen
      * Bridges
      * Hellas Tennis court
  * Update the .json file
    * Image file
    * bmp
    * wgs
    * radius
    * scale 
    * controls
  * Change index.html to use sketch.js

