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

## Tasks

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