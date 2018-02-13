In this example, we demonstrate use of OP's conditional readers to, once again, simplify complex data preparation. Code for this example can be found [here](https://github.com/salesforce/op/blob/master/helloworld/src/main/scala/com/salesforce/hw/dataprep/ConditionalAggregation.scala), and the data can be found [here](https://github.com/salesforce/op/blob/master/helloworld/src/main/resources/WebVisitsDataset/WebVisits.csv).

```bash
./gradlew -q sparkSubmit -Dmain=com.salesforce.hw.dataprep.ConditionalAggregation -Dargs="\
`pwd`src/main/resources/WebVisitsDataset/WebVisits.csv"
```
