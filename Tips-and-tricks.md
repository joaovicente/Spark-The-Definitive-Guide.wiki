## Defer REPL to execute upon line break
use the `:paste` command to accept input and use `ctrl-d` to signal end of input.
You can then use carriage return as you would in an IDE

## When an example is not compiling check the API
[Spark Scala API](https://spark.apache.org/docs/latest/api/scala/index.html)

## Stop a query
Stop a query by executing `.stop()` on the query object. When using spark-shell without assigning a `val`/`var` the shell will display the object name (e.g. `res0`) 

```scala
res0: org.apache.spark.sql.streaming.StreamingQuery = org.apache.spark.sql.execution.streaming.StreamingQueryWrapper@46441754
```

## Spark SQL builtin functions
https://spark.apache.org/docs/2.4.2/api/sql/