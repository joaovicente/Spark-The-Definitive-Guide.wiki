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

## Monitoring
TODO: Add relevant conference videos

## Scala tutorials
* [Scala exercises - Tutorial](https://www.scala-exercises.org/scala_tutorial)
* [Scala exercises - Std Lib](https://www.scala-exercises.org/std_lib)
* [Allaboutscala](http://allaboutscala.com/) - includes setting up IDEA, unit testing, etc
* [Tutorials point quick guide](https://www.tutorialspoint.com/scala/scala_quick_guide.htm) - where I started

> Also see [Cheat sheet](https://alvinalexander.com/downloads/scala/Scala-Cheat-Sheet-devdaily.pdf)
> and books: [Programming in Scala - Odersky 2016](https://learning.oreilly.com/library/view/programming-in-scala/9780981531687/) and [Scala cookbook by Alexander](https://learning.oreilly.com/library/view/scala-cookbook/9781449340292)
