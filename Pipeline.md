# Pipelining

With pipelining you can send multiple requests without waiting for replies. This can drastically improve performance
when you are sending multiple commands fast.

To use pipelining, just use the pipeline property on the RedisClient:

```kotlin
val timeWithPipelining = measureTime {
    for(i in 1..10000) {
        client.pipeline.sendCommands(RawCommand("PING"))
    }
    println(client.pipeline.receiveAll())
}

val timeWithoutPipelining = measureTime {
    for(i in 1..10000) { 
        client.connection.ping()
    }
}

println("Time with pipelining: $timeWithPipelining")
println("Time without pipelining: $timeWithoutPipelining")
```
Time with pipelining: 2-4 seconds (for me) \
Time without pipelining: (I didn't event wait it took too long)

# Transactions

With transactions, you queue up multiple commands and execute them all at once. With RedisKM you can easily do that with client.createTransaction:

```kotlin
val result = client.createTransaction { 
    queueCommands(RawCommand("SET", "key", "value"))
    queueCommands(RawCommand("GET", "key"))
    queueCommands(RawCommand("PING"))
}
println(result[1].value.toString()) //value
```
Or:
```kotlin
val transaction = client.createTransaction()
transaction.queueCommands(RawCommand("SET", "key", "value"))
transaction.queueCommands(RawCommand("GET", "key"))
transaction.queueCommands(RawCommand("PING"))
val result = transaction.execAll()
```