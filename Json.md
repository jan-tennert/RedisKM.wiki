To put a json object/array in a redis db use the following function:
```kotlin
client.json.put("json", User("John", "Doe"))

//and get it later:
val user = client.json.get<User>("json")

//some serializable class:

@Serializable
data class User(val firstName: String, val lastName: String)
```

You can get a RedisJsonObject, RedisJsonArray, and RedisJsonPrimitive to change value directly without database calls at first:

```kotlin
val users = client.json.get<RedisJsonArray>("users") //no database call

users.add(User("John", "Doe")) //now a user gets added to the users json array

println(users.get<User>(0).firstName) //gets the first user's name
```
Same with json objects:
```kotlin
val user = users.get<RedisJsonObject>("0") //no database call
user.set("firstName", "John") //now the first name gets changed
println(user.get())
```
And also with json primitives like json:
```kotlin
//lets assume the user has a field called "hasCar"
val hasCar = user.get<RedisJsonPrimitive>("hasCar") //no database call
hasCar.toggle() //boolean gets toggled
```