Start up your spark shell:

```scala
./spark-shell --jars optimus-prime-3.3.0-all.jar
```

Create your spark session:

```scala
// Set up a SparkSession as normal
import org.apache.spark.SparkConf
import org.apache.spark.sql.SparkSession

val conf = new SparkConf().setAppName("TitanicPrediction")
implicit val spark = SparkSession.builder.config(conf).getOrCreate()
```

Import optimus prime:
```scala
import com.salesforce.op._
```

Now follow along with the rest of the code from the Titanic example found [here](https://github.salesforceiq.com/einstein/optimus-prime/wiki/Example:-Titanic).


