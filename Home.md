Welcome to the RedisKM wiki!

# Introduction

You can build a new connection very easily with RedisClient:

```kotlin
val client = RedisClient.create(host = "URL", port = port, password = "password", user = "user")
client.connect()
//or
val client = RedisClient.create(url = "host:port", password = "password", user = "user")
//or 
val client = RedisClient.create {
    host = "host"
    port = 1931
    password = "password"
}

//then set a value and get it back
client.put("login", "redis", expirationDuration = 10.hours)
val login = client.get<String>("login")

//for more options on a specific element:
val login = client.get<RedisElement>("login")
//to call things like
login.persist()
login.expire(10.hours)
login.rename("newLogin")
```