# Cloud DataFlow

## Configuration

Minimal configuration block:

```
dataflow.configuration.default.basePath=./external/luigi-dataflow
```

The available configuration values:

value | default | description
---|---|---
basePath | . | the base path where all dataflpw jars will be resolved against
maxNumWorkers | 50 |
autoscalingAlgorithm | BASIC |
stagingLocation | --- | _defaults to project staging_
zone | --- | _defaults to project zone_
projectId | --- | _defaults to project id_

## Features

## Tasks

```python
class MyDataFlowJavaTask(DataFlowJavaTask):
    day = luigi.DateParameter()

    def output(self):
        return GCSFlagTarget(self.day.strftime('gs://bucket/out/%Y/%m/%d'))

    def dataflow(self):
        return "/pipeline/build/libs/pipeline-copy-1.0.jar"

    def configuration(self):
        return {
            "maxNumWorkers": "3"
        }

    def variables(self):
        return {
            'in': self.day.strftime('gs://bucket/in/%Y/%m/%d'),
            'out': self.day.strftime('gs://bucket/out/%Y/%m/%d'),
        }
```