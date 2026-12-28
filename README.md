# A live planning map for limestone mines

**One live map where a limestone mine is planned, tracked and checked against quality targets.**

![Illustration of an open-pit mine built from glowing blocks](assets/cover.jpg)

## Why it exists

A cement plant needs stone of a steady quality every week. The maps, lab results and shift reports that decide what to dig usually live in separate places, and planners join them up by hand.

## How it works

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/step-1.jpg" alt=""><br><b>1. Load the ground</b><br>The geological model is uploaded, checked and coloured by quality.</td>
    <td width="50%" valign="top"><img src="assets/step-2.jpg" alt=""><br><b>2. Plan the week</b><br>Planners pick blocks on the map and draw areas to work.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/step-3.jpg" alt=""><br><b>3. Stay on the map</b><br>Drone imagery, survey files and plans line up in one view.</td>
    <td width="50%" valign="top"><img src="assets/step-4.jpg" alt=""><br><b>4. Track progress</b><br>Each block moves from planned, to in progress, to blasted.</td>
  </tr>
</table>

## What it changes

This work began as a proof of concept for one of Asia's largest cement producers, and it played a pivotal part in InstaDigin winning the contract.

## For the technical reader

| Part | Built with |
|---|---|
| Server | Python, Flask |
| Map | Leaflet, Turf.js, canvas rendering for 11,000+ blocks |
| Drone imagery | TiTiler and cloud-optimised GeoTIFF, for files of 2 GB and more |
| Spatial data | GeoPandas, Shapely, GDAL, pandas |
| Files it reads | Shapefile, KML, CSV, GeoJSON, GeoTIFF |

---

Built at InstaDigin. The source code is proprietary, so this repository explains the work and does not contain the code.

Pictures are AI-generated illustrations. More work, with tools you can try yourself: [planwithdata.github.io](https://planwithdata.github.io)
