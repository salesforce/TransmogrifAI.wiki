## Features

The primary abstraction introduced in TransmogrifAI is that of a Feature. A Feature is essentially a type-safe pointer to a column in a DataFrame and contains all information about that column -- it's name, the type of data to be found in it, as well as lineage information about how it was derived. Features are defined using FeatureBuilders:

```
val name: Feature[Text] = FeatureBuilder.Text[Passenger].extract(_.name.toText).asPredictor
```

The above line of code defines a ```Feature``` of type ```Text``` called ```name``` that is extracted from data of type ```Passenger``` by applying the stated extract method. 

One can also define Features that are the result complex time-series aggregates. Take a look at this [example](https://github.com/salesforce/TransmogrifAI/wiki/Example%3A-Time-Series-Aggregates-and-Joins) and this [page](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#aggregate-data-readers) for more advanced reading on FeatureBuilders.

Features can then be manipulated using Transformers and Estimators. 

## Transformers

Transformers specify functions for transforming one or more Features in your data to one or more *new* Features. Here is an example of applying a tokenizing Transformer to the name Feature defined above:

```
val tokens = new TextTokenizer[Text]().setAutoDetectLanguage(true).setInput(name).getOutput()
```

Here the output ```tokens``` is a new Feature of type ```TextList```. Because Features are strongly typed, it is also possible to create shortcuts for these Transformers and create a Feature operation syntax. The above line could alternatively have been written as:

```
val tokens = name.tokenize()
``` 
For more reading about creating new Transformers and shortcuts, follow the links [here](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#transformers) and [here](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#creating-shortcuts-for-transformers-and-estimators).