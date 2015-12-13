#Configuration management

The configuration of **luigi-gcloud** can look complex at first but with a minimum number of entries you will get started quickly. The system is designed to be used in a production environment where you will have another configuration on the **developers** machine, as have a **staging** pipeline followed by a **production** setup. It's also flexible enough to have different separate workflows with other default.

## Config File
The configuration of the luigi-gcloud plugs in to the config mechanism of luigi. Luigi reads all its config values out of one file:  

```
/etc/luigi/client.cfg
```

But luigi-gcloud does support multiple configurations into the single config file. It uses a certain format to define it's values. The format is explained in detail later on this page, but here you have an example and how to force your current Luigi workflow to use this configuration.

```
[gcloud]
api.project.examples.auth.method=default
api.project.examples.number=0000000000000
api.project.examples.id=my-project-name
api.project.examples.staging=gs://bucket/staging/

dataflow.configuration.examples.runner=DataflowPipelineRunner
dataflow.configuration.examples.zone=europe-west1-d
dataflow.configuration.examples.basePath=./external/luigi-dataflow
dataflow.configuration.examples.maxnumworkers=1
dataflow.java.path=java

bigquery.configuration.examples.tempDataset=work_temp

dataproc.configuration.examples.clusterName=cluster-1

var.configuration.examples.bucket=bucket
var.configuration.examples.foo=bar
```

In the example you see all the patterns that are supported. At the top you'll find the project configuration, followed by the service specific configuration values. And at the bottom you'll find variables that you can use in the gcloud tasks.

##Loading the correct config

Having multiple configuration gives you need tell the workflow to load the correct one. You do this by calling load_default_client('project','config') before the run of luigi. If you don't do this the **default** configuration will be loaded. 

```python
from luigi_gcloud.gcore import load_default_client

if __name__ == "__main__":
    setup_interface_logging('examples/logging.ini')
    load_default_client("examples", "examples")
    luigi.run()
```

##Config Formatting

###Project
api.project.&lt;project&gt;.&lt;variable&gt;.&lt;value&gt; 

###Service
&lt;service&gt;.configuration.&lt;config&gt;.&lt;variable&gt;

###Variables
var.configuration.&lt;config&gt;.&lt;variable&gt;
