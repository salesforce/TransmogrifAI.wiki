## Features

The primary abstraction introduced in TransmogrifAI is that of a Feature. A Feature is essentially a type-safe pointer to a column in a DataFrame and contains all information about that column -- it's name, the type of data to be found in it, as well as lineage information about how it was derived. Features are defined using FeatureBuilders:

```
val name: Feature[Text] = FeatureBuilder.Text[Passenger].extract(_.name.toText).asPredictor
```

The above line of code defines a ```Feature``` of type ```Text``` called ```name``` that is extracted from data of type ```Passenger``` by applying the stated extract method. 

One can also define Features that are the result complex time-series aggregates. Take a look at this [example](https://github.com/salesforce/TransmogrifAI/wiki/Example%3A-Time-Series-Aggregates-and-Joins) and this [page](https://github.com/salesforce/TransmogrifAI/wiki/Developer-Guide#aggregate-data-readers) for more advanced reading on FeatureBuilders.

 
