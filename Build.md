### Building a new map

* Produce a .png or .bmp file.
* Use measure.coffee to digitize the controls and three refererence points
  * Update measure.coffee, line 10 and 11
  * Change index.html to use measure.js
  * Make the radius same size as the control circles
  * Start digitizing the controls
  * Finish with the three reference points. They should form a triangle with as large area as possible.
  * Use F12 to find the bitmap coordinates
  * Reference points must be found on Google Maps
    * Click on Google Map to find lat and long
    * Swap lat and long
    * Examples
      * Houses
      * Road Junctions
      * Bridges
      * Small islands
  * Update the .json file
    * Image file
    * bmp
    * wgs
    * radius
    * scale 
    * controls
  * Change index.html to use sketch.js
