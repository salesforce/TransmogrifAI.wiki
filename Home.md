### About

Octopus Prime (aka Optimus Prime) is an **AutoML** library written in Scala that runs on top of Spark. It was developed with a focus on enhancing machine learning **developer productivity** through **machine learning automation**, and an API that enforces **compile-time type-safety**, **modularity** and **reuse**. 

Use Optimus Prime if you need a machine learning library to:
* Rapidly train good quality machine learnt models with **minimal hand tuning**
* Build modular, reusable, strongly typed machine learning workflows

Optimus Prime is compatible with Spark 2.2.1 and Scala 2.11.
 
----

### Guiding Principles 

**Automation**:
Optimus Prime has numerous Estimators (algorithms) that make use of Optimus Prime feature types to automate feature engineering, feature selection, and model selection. Using these together with Optimus Prime code-gen tools, the time taken to develop a very good model can be reduced from **several weeks** to **a couple of hours**!

**Modularity and reuse**:
Optimus Prime enforces a strict separation between ML workflow definitions and data manipulation, ensuring that code written using Optimus Prime is inherently modular and reusable. 

**Compile-time type safety**:
Machine learning workflows built using Optimus Prime are strongly typed. This means developers get to enjoy the many benefits of compile-time type safety, including code completion during development and fewer runtime errors. Workflows no longer fail several hours into model training because you tried to divide two strings! 

**Transparency**:
The type-safe nature of Optimus Prime ensures increased transparency around inputs and outputs at every stage of your machine learning workflow. This in turn greatly reduces the amount of tribal knowledge that inevitably tends to accumulate around any sufficiently complex machine learning workflow.  

----

### Motivation

_Building real life machine learning applications needs a fair amount of tribal knowledge and intuition. Coupled with the explosion of ML use cases in the world that need to be addressed, there is a need for tools that enable rapid prototyping and development of machine learning pipelines. We believe that automation is the key to making machine learning development truly scalable and accessible._

Creating an ML model for a particular application requires many steps, usually manually performed by a data scientist or engineer. These steps include ETL, feature engineering, model selection (including hyper-parameter tuning), safeguarding against data leakage, operationalizing models, scoring and updating models.

![Alt text](https://github.com/salesforce/op/raw/master/resources/pipeline.png?raw=true)

If your organization or product has multiple use cases, it is necessary to create many individually tuned models (for each such use case). Scaling this is difficult, time consuming and expensive.

![Alt text](https://github.com/salesforce/op/raw/master/resources/pipelineN.png?raw=true)

Optimus Prime provides a solution for these use cases by automating feature engineering, feature selection (including data leakage detection), model selection and hyper-parameter tuning with a simple interface that allows users to focus on what they are trying to model rather than ML details.

## AutoML
The AutoML functionality provided by Optimus Prime allows development of specialized machine learning applications across many different customers in a code-once "meta" workflow.

### Feature engineering
Optimus Prime vectorizers (shortcut  ```.autoTransform()``` , aka ```.transmogrify()``` ) take in a sequence of features, automatically apply default transformations to them based on feature types (e.g. split Emails and pivot out the top K domains) and combine them into a single vector. This is in essence the automatic feature engineering Stage of Optimus Prime.
![Alt text](https://github.com/salesforce/op/raw/master/resources/feateng.png?raw=true)

```scala
val features = Seq(email, phone, age, subject, zipcode).autoTransform()
```
Of course specific feature engineering is also possible and can be used in combination with automatic type specific transformations.
This can be manipulated directly by users (using type safe operations with editor tab completion) to achieve the desired feature engineering steps:

```scala
val ageGroup = age.bucketize(splits = Seq(0, 10, 18, 40, 60, 120)).toMultiPickList().pivot()
```
### Feature Selection
The feature selection step happens within the sanity checker. It does the following:

1. Analyze every feature and out put descriptive statistics such as mean, min, max, variance, number of nulls to ensure features have acceptable ranges
2. Compute association of every feature to the label (correlations, cramersV, pointwise mutual information and other statistical tests) and drop those with low predictive power
3. Detect data leakage (having information that mirrors what you are trying to predict - which would not be available in scoring).


```scala
val checkedFeatures = new SanityChecker().setInput(label, features).getOutput()
```

### Model selection and tuning
Optimus Prime will select the best model and hyper-parameters for you based on the class of modeling you are doing (eg. Classification, Regression etc.).
Smart model selection and comparison gives the next layer of improvements over traditional ML workflows.

```scala
val (pred, raw, prob) = BinaryClassificationModelSelector().setInput(label, checkedFeatures).getOutput()
```

Of course, you can use a single model with manually chosen hyper-parameters if you prefer.

```scala
val (pred, raw, prob) = new OpRandomForest()
   .setMaxDepth(5)
   .setMinInfoGain(0.1)
   .setNumTrees(100)
   .setInput(label, checkedFeatures)
   .getOutput()
```
### Putting it all together

```scala
case class Schema
(
  id: Int,
  email: Option[String],
  phone: Option[String],
  age: Int,
  subject: Option[String],
  zipcode: Option[String],
  label: int
)

//Build Features
val email = FeatureBuilder.Email[Schema].extract(asEmail(_.getEmail)).asPredictor
val phone = FeatureBuilder.Phone[Schema].extract(asPhone(_.getPhone)).asPredictor
val subject = FeatureBuilder.Text[Schema].extract(asText(_.getSubject)).asPredictor
val zipcode = FeatureBuilder.PostalCode[Schema].extract(asPostalCode(_.getZipcode)).asPredictor
val age = FeatureBuilder.Real[Schema].extract(_.getAge.toReal).asPredictor
val label = FeatureBuilder.RealNN[Schema].extract(_.label.toRealNN).asResponse

//Automated Feature Engineering
val features = Seq(email, phone, age, subject, zipcode).autoTransform()

//Automated Feature Selection
val checkedFeatures = new SanityChecker().setInput(label, features).getOutput()

//Automated Model Selection
val (prediction, rawPrediction, probability) = BinaryClassificationModelSelector().setInput(label, checkedFeatures).getOutput()

//Training Data
val trainDataReader = DataReaders.Simple.csvCase[Schema](path = Some("PathToDataFile"), key = _.id.toString)

//Create and fit workflow
val workflow = new OpWorkflow().setResultFeatures(label, rawPrediction, probability, prediction).setReader(trainDataReader)
val fittedWorkflow = workflow.train()
```
