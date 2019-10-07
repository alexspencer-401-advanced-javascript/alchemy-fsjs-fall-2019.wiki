# Read: Class 16 | Alex Spencer

## Article: Aggregation Pipeline

### Material(s): https://docs.mongodb.com/manual/core/aggregation-pipeline/

- "The aggregation pipeline is a framework for data aggregation modeled on the concept of data processing pipelines. Documents enter a multi-stage pipeline that transforms the documents into aggregated results."
- It's essentially MongoDB's query engine. 
- Basically each stage of the aggregation pipeline transforms documents in a specified way (by the user). Pipeline can also generate new documents, or filter through existing documents. 
- There is a large number of pipeline stages that one can use. They can be found [here](https://docs.mongodb.com/manual/reference/operator/aggregation-pipeline/#aggregation-pipeline-operator-reference)!
- Pipeline Expressions: 
   * Some pipeline stages require an expression, which specify the transformation of the document.