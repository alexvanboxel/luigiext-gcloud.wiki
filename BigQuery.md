# BigQuery

## Configuration

Minimal configuration block:

```
bigquery.configuration.default.tempDataset=work_temp
```

The available configuration values:

value | default | description
---|---|---
basePath | . | the base path where all dataflpw jars will be resolved against
createDisposition | CREATE_IF_NEEDED | 
writeDisposition | WRITE_APPEND | 
allowLargeResults | false | 
tempDataset | work_temp | 
destinationFormat | NEWLINE_DELIMITED_JSON | 

## Features

* Load data from Cloud Storage into BigQuery
* Execute BigQuery queries and outputs them to another table or **storage**
* Can substitute **parameters** in a query
* Check existence of tables or execute a query for existence of data in a dataset
* Can write marker files to prevent re-execution

## Missing

* Pure Extract Task
* Create View Task

## Tasks

### BigQueryLoadTaks

this task will load data from Cloud Storage into BigQuery.

method | use | description
---|---|---
name | optional | name of the job, not used
configuration | optional | overwrite default or globally defined job parameters
variables | optional | substitution in the name
source | required | the source on Google Cloud Storage
table | required (or use destination) | the query output table
output | optional | if present (as GCS file) it will write an empty file as a marker to prevent re-execution

```python
class MyBigQueryLoadTask(BigQueryLoadTask):
    day = luigi.DateParameter()

    def schema(self):
        return [
            {"name": "col1", "type": "timestamp", "mode": "nullable"},
            {"name": "col2", "type": "string", "mode": "nullable"}
        ]

    def source(self):
        return gs://bucket/import/part*'

    def table(self):
        return self.day.strftime("project:dataset.snapshot%Y%m%d")

    def configuration(self):
        return {
            "createDisposition": "CREATE_IF_NEEDED",
            "writeDisposition": "WRITE_TRUNCATE",
        }

    def variables(self):
        return {
            'year': self.day.strftime('%Y'),
            'month': self.day.strftime('%m'),
            'day': self.day.strftime('%d')
        }
```

### BigQueryTask

This task handles BigQuery execution and will save the output to another table or Google Cloud Storage. It will also handle large output, where the service can't save the output directly to storage. With large output it will create an intermediate table. 

method | use | description
---|---|---
query_file | required (or use query) | the local file location of query
query | required (or use query_file) | the query as a string
name | optional | name of the job, not used
configuration | optional | overwrite default or globally defined job parameters
variables | optional | query variables, passed to the BigQuery script. They are also used for substitution in the name
destination | required (or use table) | the query output destination on Google Cloud Storage
table | required (or use destination) | the query output table
output | optional | if present (as GCS file) it will write an empty file as a marker to prevent re-execution

```python
class MyBigQueryTask(BigQueryTask):
    day = luigi.DateParameter()

    def query_file(self):
        return 'example/test.bq'

    def destination(self):
        return 'gs://bucket/export/part*'

    def configuration(self):
        return {
            "createDisposition": "CREATE_IF_NEEDED",
            "writeDisposition": "WRITE_TRUNCATE",
        }

    def variables(self):
        return {
            'year': self.day.strftime('%Y'),
            'month': self.day.strftime('%m'),
            'day': self.day.strftime('%d')
        }
```