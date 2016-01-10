# Getting started

## Requirements

* Python 2.7
* Java 1.8 (for the DataFlow example)
* Storage bucket
* BigQuery dataset (examples)


```
github 
virtualenv .env
source .env/bin/activate
python setup.py install
```


Example of config (default account):

 $ cat /etc/luigi/client.cfg

```
[gcloud]
api.project.examples.auth.method=default
api.project.examples.number=0000000000000
api.project.examples.id=my-project-name

dataflow.configuration.examples.stagingLocation=gs://my-bucket/staging/
dataflow.configuration.examples.runner=DataflowPipelineRunner
dataflow.configuration.examples.zone=europe-west1-d
dataflow.configuration.examples.basePath=./external/luigi-dataflow
dataflow.configuration.examples.staging=gs://my-bucket/staging/
dataflow.configuration.examples.maxnumworkers=1

var.configuration.examples.bucket=my-bucket

dataflow.java.path=java
```

Example of config (local auth with secret):

 $ cat /etc/luigi/client.cfg

```
[gcloud]
api.project.examples.auth.method=secret
api.project.examples.auth.secret.file=/Users/alexvanboxel/flow/testsecret.json
api.project.examples.auth.credentials.file=/Users/alexvanboxel/flow/credentials.json
api.project.examples.number=0000000000000
api.project.examples.id=my-project-name
```

Example of config (in cloud service account):

 $ cat /etc/luigi/client.cfg

```
[gcloud]
api.project.examples.auth.method=service
api.project.examples.number=0000000000000
api.project.examples.id=my-project-name
```

# Examples

## Building the jobs

The examples includes jobs written in Scala and Java. If you want to run the complete example workflow you will need to build them. They use gradle to build them, so you only need Java installed on your machine.

```
cd external/luigi-dataflow
./gradlew build
cd external/luigi-spark
./gradlew build
```

