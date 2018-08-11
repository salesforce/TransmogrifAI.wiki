## Features

The primary abstraction introduced in TransmogrifAI is that of a Feature. A Feature is essentially a type-safe pointer to a column in a DataFrame and contains all information about that column -- it's name, the type of data to be found in it, as well as lineage information about how it was derived. Features are defined using FeatureBuilders:

```scala
val name: Feature[Text] = FeatureBuilder.Text[Passenger].extract(_.name.toText).asPredictor
val age: Feature[RealNN] = FeatureBuilder.RealNN[Passenger].extract(_.age.toRealNN).asPredictor
```

The above lines of code define two ```Features``` of type ```Text``` and ```RealNN``` called ```name``` and ```age``` that are extracted from data of type ```Passenger``` by applying the stated extract methods. 

One can also define Features that are the result of complex time-series aggregates. Take a look at this [example](https://github.com/salesforce/TransmogrifAI/wiki/Example%3A-Time-Series-Aggregates-and-Joins) and this [page](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#aggregate-data-readers) for more advanced reading on FeatureBuilders.

Features can then be manipulated using Transformers and Estimators to produce new Features. 

## Transformers

Transformers specify functions for transforming one or more Features to one or more *new* Features. Here is an example of applying a tokenizing Transformer to the ```name``` Feature defined above:

```scala
val tokens = new TextTokenizer[Text]().setAutoDetectLanguage(true).setInput(name).getOutput()
```

Here the output ```tokens``` is a new Feature of type ```TextList```. Because Features are strongly typed, it is also possible to create shortcuts for these Transformers and create a Feature operation syntax. The above line could alternatively have been written as:

```scala
val tokens = name.tokenize()
``` 
TransmogrifAI provides an easy way for wrapping all Spark Transformers, and additionally provides many Transformers of its own. For more reading about creating new Transformers and shortcuts, follow the links [here](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#transformers) and [here](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#creating-shortcuts-for-transformers-and-estimators).

## Estimators

Estimators specify algorithms that can be applied to one or more Features to produce Transformers that in turn produce new Features. Think of Estimators as learning algorithms, that need to be fit to the data, in order to then be able to transform it. Users of TransmogrifAI do not need to worry about the fitting of algorithms, this happens automatically behind the scenes when a TransmogrifAI workflow is trained. Below we see an example of a use of a bucketizing estimator that determines the buckets that maximize information gain when fit to the data, and then transforms the Feature ```age``` to a new bucketized Feature of type  ```OPVector```:

```scala
val bucketizedAge = new DecisionTreeNumericBucketizer[Double, Real]().setInput(label, age).getOutput()
```

Similar to Transformers above, one can easily create shortcuts for Estimators, and so the line of code above could have been alternatively written as: 

```scala
val bucketizedAge = age.autoBucketize(label = label)
```
TransmogrifAI provides an easy way for wrapping all Spark Estimators, and additionally provides many Estimators of its own. For more reading about creating new Estimators follow the link [here](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#estimators)

## Workflows

