We provide a convenient way to bootstrap you first project with Optimus Prime using the OP CLI.
As an illustration, let's generate a binary classification model with the Titanic passenger data.

### Prerequisites
* Java 1.8
* Spark 2.2.1 - [Download](https://spark.apache.org/downloads.html), unzip it and then set an environment variable: `export SPARK_HOME=<SPARK_FOLDER>`

### Quick Start
Clone the Optimus Prime repo:
```bash
git clone https://github.com/salesforce/op.git
```

Build the OP CLI by running:
```bash
cd ./op
./gradlew cli:shadowJar
alias op="java -cp `pwd`/cli/build/libs/\* com.salesforce.op.cli.CLI"
```
Finally generate your Titanic model project (follow the instructions on screen):
```
op gen --input `pwd`/test-data/PassengerDataAll.csv \
  --id passengerId --response survived \
  --schema `pwd`/test-data/PassengerDataAll.avsc Titanic
```  