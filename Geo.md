There are some geo-specific commands which can help you with calculating distances etc.

To add geospatial items to a sorted set, use the following command:
```kotlin
client.geo.add("Locations", 42.696552, 23.32601, "SomePositon")
client.geo.add("Locations", 112.696552, 54.32601, "SomePositon2")

val distance = client.geo.distanceBetween("Locations", "SomePositon", "SomePositon2", GeoLocation.DistanceUnit.Feet)

//or search for locations in a sorted set
val query: List<GeoQuery> = client.geo.search("Locations") {
    fromLonLat(52.520007, 13.404954) //the center point are these coordinates
    byRadius(100.0, GeoLocation.DistanceUnit.KILOMETER) //search in a radius of 100 km
    withDistance() //return the distance from the center point along the name of the location
    ascending() //return the locations in ascending order
}
```