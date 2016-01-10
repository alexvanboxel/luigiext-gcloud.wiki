# Getting started

## Requirements

You need the following software installed on your machine:

* Python 2.7
* Java 1.8 (for the DataFlow/DataProc example)

You also need the following Google Cloud services for the examples: 

* Storage bucket
* BigQuery dataset named **examples**
* DataProc cluster named **cluster-1**

## Getting the code

Just checkout luigext-gcloud.git from Github in enough to get you started. Running the setup script will also download luigi. A good practice is to use virtual-environment to manage your dependencies and separate your workflows from the rest of your Python code. 

```
git clone https://github.com/alexvanboxel/luigiext-gcloud.git
virtualenv .env
source .env/bin/activate
python setup.py install
```

Once the software is installed you should start the luigi deamon

```
sudo .env/bin/luigid --background
```

Now you can access the luigid progress page at http://localhost:8082/

## Configuration

Before we can really start with examples we need to tell luigi-gcloud where your service live. This is done in the standard luigi configuration file that lives in **/etc/luigi/client.cfg**. Add a **[gcloud]** block with the Google Cloud specific configuration. Here is an example using the __default acounth__ (it will use the credentials you are logged in with the gcloud command line, check with **gcloud config list**).

Change the values to point to **your** services.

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

if your running on Google Compute you can use the service account, by changing:

```
api.project.examples.auth.method=service
```

or if you're using a secret/credential pair, by changing:

```
api.project.examples.auth.method=secret
api.project.examples.auth.secret.file=/Users/alexvanboxel/flow/testsecret.json
api.project.examples.auth.credentials.file=/Users/alexvanboxel/flow/credentials.json
```

For more detailed information on configuration, read the [[Configuration]] section.

# Examples

## Building the jobs

The examples includes jobs written in Scala and Java. If you want to run the complete example workflow you will need to build them. They use gradle to build them, so you only need Java installed on your machine.

```
cd external/luigi-dataflow
./gradlew build
cd external/luigi-spark
./gradlew build
```

With the external jobs build, Google services setup, luigi configured and the cluster running you're ready to start the examples:

```
python examples/example.py ExamplesAll
```

Don't forget to monitor your jobs via the Luigi visualiser:

http://localhost:8082/static/visualiser/index.html#ExamplesAll()

And follow the progress via Cloud Logging (Custom Logging)