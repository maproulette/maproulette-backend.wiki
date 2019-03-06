DEPRECATED - Please see [Help and Resources](https://github.com/osmlab/maproulette3/wiki/Help-and-Resources) for the latest information regarding creating challenges.

Creating MapRoulette challenges has never been easier. You can use [the API]() or the brand new Challenge Wizard. I will cover the API in a future post. I have already covered the Wizard in general in [a previous post](https://github.com/maproulette/maproulette2/wiki/Introducing-New-MapRoulette---Part-1.-Creating-and-Maintaining-Challenges), but right now I want to focus on creating a Challenge with a GeoJSON file.

In my example case, I have a GeoJSON file containing all the bus stop locations in Utah. I downloaded these as a Shapefile from the [Utah GIS portal](https://gis.utah.gov/) and converted them to GeoJSON using QGIS (there are other methods too, like `ogr2ogr` but I am too old for that). The result looks like this:

```geojson
{
    "type": "FeatureCollection",
    "crs": {
        "type": "name",
        "properties": {
            "name": "urn:ogc:def:crs:OGC:1.3:CRS84"
        }
    },
    "features": [
        {
            "type": "Feature",
            "properties": {
                "StopId": 13840.0,
                "StopName": "HILL FIELD RD @ 1891 N",
                "StreetNum": 1891.0,
                "OnStreet": "N HILL FIELD RD",
                "AtStreet": "ANTELOPE DR",
                "City": "LAYTON",
                "InService": 1,
                "Bench": 0,
                "Shelter": 0,
                "Lighting": 0,
                "Garbage": 0,
                "Bicycle": 0,
                "Transfer": 1,
                "LocationUs": "Bus Stop",
                "UTAStopID": "101001"
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -111.97361202442978,
                    41.08738199558664
                ]
            }
        },
...
```

With this GeoJSON, I go to MapRoulette. After logging in, I go to my Project and create a new Challenge. (For more details on this, see my original post on creating challenges.) I enter the basic information for the Challenge:

![basic](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.55.09%20PM.png)

Then I go to the next screen to choose my GeoJSON file:

![geojsonchooser](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.55.21%20PM.png)

I choose sensible numbers for the default zoom levels and base map:

![basemap](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.55.40%20PM.png)

And then I can complete my Challenge.

![completebuilding](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.55.49%20PM.png)

After a while I hit refresh in the browser and see that my Challenge is complete, with a little over 6000 tasks. This is the same as the Feature count in the original Shapefile, so I am happy. I can now go to a random task:

![randomtaskstart](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.56.04%20PM.png)

And see what the challenge looks like:

![lookslike](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%202.20.10%20PM.png)

Looks pretty good! I can also click on the marker to see the GeoJSON properties:

![balloon](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%201.56.21%20PM.png)

Now everyone can help add bus stops near me!

## But wait...

A word on the quality of this Challenge. It is really hard to verify that a bus stop actually exists using just Bing imagery. So this Challenge may not be suitable for anyone who does not already know the area very well. Another good source for people who don't know the local area is OpenStreetCam or Mapillary imagery. Without knowing if there is coverage for these sources, the Challenge can be hit or miss.

![OSC](https://mvexel-image-hosting.s3.amazonaws.com/Screen%20Shot%202016-12-08%20at%202.02.16%20PM.png)

Finally, MapRoulette does not (yet) add the location of the new node to JOSM or iD when you click 'Edit', so you end up switching back and forth between MapRoulette and editor to figure out where to add the bus stop.

In the future, we want to extend MapRoulette to support better handling of GeoJSON source data:

* Automatic adding of the feature to JOSM or iD (if possible) when clicking 'Edit'
* parsing of GeoJSON properties and adding them as tags for the new feature

So with a properly formatted GeoJSON you could take most of the hard work out of mapper's hands and they would just need to verify and upload. That would be great progress for community-driven human imports. Please help make this happen, contribute to MapRoulette!

Happy Mapping!