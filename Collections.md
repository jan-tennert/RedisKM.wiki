Like the json module, the collections in redis can be changed without changing the whole value of the key.

For example in lists (normal kotlin lists):
```kotlin
val list = client.getList<RedisList>("list") //no call
list.add("Some value") //now the list got a new value
```

or hashes (kotlin maps):

```kotlin
val hash = client.getHash("hash") //no call
hash.put("key", "value") //call
println(hash.get("key")) //call
println(hash.size()) //call
println(hash.getKeys()) //call
```

and also sets (kotlin sets):
```kotlin
val set = client.getSet("set") //no call
set.add("entry") //call
println(set.size()) //call
println(set.getDifference("set2")) //call
```
Sorted sets are kinda like a map with a double key and a string value sorted by the double key:
```kotlin
val set = client.getSortedSet("sortedset")
set.add(
   mapOf(
    2.0 to "value",
   )
)

println(set.indexOf("value"))
println(set.scoreOf("value"))
```