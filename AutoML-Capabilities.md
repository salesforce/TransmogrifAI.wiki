
## Vectorizers and Transmogrification

This is the Stage that automates the feature engineering step in the machine learning pipeline.

TransmogrifAI [tranmogrifier](https://github.com/salesforce/TransmogrifAI/blob/master/core/src/main/scala/com/salesforce/op/stages/impl/feature/Transmogrifier.scala) (shortcut ```.transmogrify()```) take in a sequence of features, automatically apply default transformations to them based on feature types (e.g. imputation, null value tracking, one hot encoding, tokenization, split Emails and pivot out the top K domains) and combine them into a single vector.  

```scala
val features = Seq(email, phone, age, subject, zipcode).transmogrify()
```


If you want to do the feature engineering at a single feature level, you can do so in combination with automatic type specific transformations. Each feature type has an associated ```.vectorize(....)``` method that will transform the feature into a feature vector given some input parameters. Each ```.vectorize(....)``` method behaves differently according to the type of feature being transformed. 

```scala
val emailFeature = email.vectorize()
val features = Seq(emailFeature, phone, age, subject, zipcode).transmogrify()
```

For advanced users, you can also completely [skip automatic feature engineering](Developer-Guide#skip-transmogrification).

## SanityChecker

This is the Stage that automates the feature selection step in the machine learning pipeline.

The SanityChecker is an Estimator that can analyze a particular dataset for obvious issues prior to fitting a model on it.  It applies a variety of statistical tests to the data based on Feature types and discards predictors that are indicative of [label leakage](http://machinelearningmastery.com/data-leakage-machine-learning/) or that show little to no predictive power. In addition to flagging and fixing data issues, the SanityChecker also outputs statistics about the data for diagnostics and insight generation further down the ML pipeline.

The SanityChecker can be instantiated as follows:

```scala
// Add sanity checker estimator
val checkedFeatures = new SanityChecker().setRemoveBadFeatures(true).setInput(label, features).getOutput()
```
For advanced users, check out how to [customize default parameters] (Developer-Guide#sanitychecker) and peek into the SanityChecker metadata using model insights.

## RawFeatureFilter

One of the fundamental assumptions of machine learning is that the data you are using to train your model reflects the data that you wish to score. TransmogrifAI has an optional stage after data reading that allows to to check that your features do not violate this assumption and remove any features that do. This stage is called the [RawFeatureFilter](https://github.com/salesforce/TransmogrifAI/blob/master/core/src/main/scala/com/salesforce/op/filters/RawFeatureFilter.scala), and to use it you simply call the method `withRawFeatureFilter(Some(trainReader), Some(scoreReader),...)` on your [Workflow](https://github.com/salesforce/op/blob/master/core/src/main/scala/com/salesforce/op/OpWorkflow.scala#L360). This method takes the training and scoring data readers as well as some optional settings for when to exclude features (If you specify the data path in the [OpParams](https://github.com/salesforce/op/blob/master/features/src/main/scala/com/salesforce/op/OpParams.scala) passed into the Workflow you will need to set the score data path in the `alternateReaderParams`).  It will load the training and scoring data and exclude individual features based on fill rate, retaliative fill rate between training ans scoring, or differences in the distribution of data between training and scoring. This stage can eliminate many issues, such as leakage of information that is only filled out after the label and changes in data collection practices, before they effect your model.

## ModelSelectors

The ModelSelector is an Estimator that uses data to find the best model. BinaryClassificationModelSelector is for  binary classification tasks, multi classification tasks can be done using MultiClassificationModelSelector. Best Regression model are done through RegressionModelSelector. Currently the possible classification models that can be applied in the selector are` LogisticRegression`, `DecisionTrees`, `RandomForest` and `NaiveBayes`. The possible regression models are ` LinearRegression`, `DecisionTrees`, `RandomForest` and `GBTrees`. The best model is selected via a CrossValidation or TrainingSplit, by picking the best SparkML model and wraping it. It is also possible to perform hyperparameter tuning for each model through a grid search.
An example is binary classification model selection between `LogisticRegression` and `RandomForest`  : 

```scala
val modelSelector = BinaryClassificationModelSelector()
    .setInput(survived, passengerFeatures)
    .setModelsToTry(LogisticRegression, RandomForest)
```

It is possible to set CrossValidation parameters such as the number of folds  or the evaluation metric (`AUROC` or `AUPR`) :

```scala
val modelSelector = BinaryClassificationModelSelector
 .withCrossValidation(numFolds = 10, validationMetric = Evaluators.BinaryClassification.auROC)
 .setModelsToTry(LogisticRegression, RandomForest)
 .setInput(survived, passengerFeatures)
```

Before evaluating each model,  it is possible for the BinaryClassificationModelSelector to balance the dataset by oversampling the minority class and undersampling the majority class. The user can decide on the balancing by for instance setting the targeted  proportion for the minority class the balanced dataset : 

```scala
val modelSelector = BinaryClassificationModelSelector
 .withCrossValidation(Option(DataBalancer(sampleFraction = 0.2)), numFolds = 10, validationMetric = Evaluators.BinaryClassification.auROC)
 .setModelsToTry(LogisticRegression, RandomForest)
 .setInput(survived, passengerFeatures)
```

Finally, each potential model can have its hyper-parameters tuned for the model selection. In case of setting multiple values for the same parameter,  ModelSelector will add a grid that will be used during Cross Validation via grid search: 

```scala
modelSelector.setLogisticRegressionRegParam(0.1)
             .setLogisticRegressionMaxIter(10, 100)
             .setRandomForestMaxDepth(2, 5, 10)
             .setRandomForestNumTrees(10)
```


The return type of the BinaryClassificationModelSelector (and MultiClassificationModelSelector) is a triplet of numeric, vector, and vector features representing the prediction, raw prediction and normalized raw prediction (or probability) columns outputted by the model selector once it is fit and applied to raw data.

```scala
val (pred, rawPred, prob): (Feature[RealNN], Feature[OpVector], Feature[OpVector]) =
    modelSelector.getOutput()
```
