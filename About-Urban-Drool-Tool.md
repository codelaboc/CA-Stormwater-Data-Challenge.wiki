_Welcome to the Urban Drool Tool docs!_

# Project 
[Project board](https://github.com/codelaboc/CA-Stormwater-Data-Challenge/projects/1)

## Setup

## Tools
* .zip of data in R (includes .dbf) from OC Public Works & Moulton Niguel Water District
* Mapbox Studio (ask a CodeLab organizer for account info), GL JS API
* GitHub Pages (Jekyll)

## Structure
Basemap, Tileset, Dataset (provided by CA Data Collaborative)

Shape file (.shp) contains point / line / polygon
* bright blue point = discharge points (stormwater drains)
* orange polygon (set at 0 fill color opacity) = census blocks
* light blue polygon = discharge tributaries

## Tips
* blue is best for water-related data
* points/lines are most visible when layered on top of polygons
* [bleeding map canvas with CSS](https://github.com/codelaboc/CA-Stormwater-Data-Challenge/issues/7)

## Features

* To click on points for more info > Display a popup on click > using Mapbox Classic / Leaflet > Mapbox GL JS (Mapbox is built on top of Leaflet) `<div class="leaflet-popup-pane"></div>`  > GeoJSON provides keys & values

## Questions/To-Do List
* Separating UI from data
* Adding input box for user to enter address and find nearest storm drain
* Indicating areas outside of region (ex: gray-out?)
* Using census blocks to compare water usage with # of residents vs. industrial water waste, income levels
* Converting polygon data as .shp files to GeoJSON (because Mapbox only takes GeoJSON data)
* Where is the geodata/coordinates stored on Mapbox? > back-end?
* Referring to data
* Returning [Mapbox geocoder](https://www.mapbox.com/mapbox-gl-js/example/mapbox-gl-geocoder/) > Where is search bar getting the location? https://github.com/codelaboc/CA-Stormwater-Data-Challenge/issues/9
* When map loads, add an empty feature collection so we can put a point in it
  - Markers on this layer
  - ev = event
  - getSource
* How to do a popup in Mapbox GL

https://www.mapbox.com/mapbox-gl-js/example/point-from-geocoder-result/
https://www.mapbox.com/mapbox-gl-js/example/popup/

# Resources for writing documentation 

* [@kosamari's tweet](https://twitter.com/kosamari/status/838230992951328768)
  - subject-verb-object (active voice)
  - include “signposts” (words that help relate parts of a sentence)
  - eliminate ambiguity
  - avoid uncommon words and nonliteral usages (like slang or irony)
  - rewrite text that does translate literally
* http://webstandardssherpa.com/reviews/wayfinding-writing-for-accessibility/
* Example documentation: https://devdocs.io/ 
* https://github.com/adobe/brackets/wiki/How-to-Report-an-Issue
