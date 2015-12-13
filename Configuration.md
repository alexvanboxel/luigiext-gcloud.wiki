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
api.project.prjexamples.auth.method=default
api.project.prjexamples.number=0000000000000
api.project.prjexamples.id=my-project-name
api.project.prjexamples.staging=gs://bucket/staging/

dataflow.configuration.cfgexamples.runner=DataflowPipelineRunner
dataflow.configuration.cfgexamples.zone=europe-west1-d
dataflow.configuration.cfgexamples.basePath=./external/luigi-dataflow
dataflow.configuration.cfgexamples.maxnumworkers=1
dataflow.java.path=java

bigquery.configuration.cfgexamples.tempDataset=work_temp

dataproc.configuration.cfgexamples.clusterName=cluster-1

var.configuration.cfgexamples.bucket=bucket
var.configuration.cfgexamples.foo=bar
```

In the example you see all the patterns that are supported. At the top you'll find the project configuration, followed by the service specific configuration values. And at the bottom you'll find variables that you can use in the gcloud tasks.

##Loading the correct config

Having multiple configuration gives you need tell the workflow to load the correct one. You do this by calling load_default_client('project','config') before the run of luigi. If you don't do this the **default** configuration will be loaded. 

```python
from luigi_gcloud.gcore import load_default_client

if __name__ == "__main__":
    setup_interface_logging('examples/logging.ini')
    load_default_client("prjexamples", "cfgexamples")
    luigi.run()
```

##Config Formatting

###Project
api.project.**&lt;project&gt;**.**&lt;variable&gt;**.**&lt;value&gt;** 

###Service
**&lt;service&gt;**.configuration.**&lt;config&gt;**.**&lt;variable&gt;**

```
bigquery.configuration.cfgexample.tempDataset=work_temp
```

```python
class CopyBigQueryToStorage(BigQueryTask):

    def variables(self):
        return {
            'temp_dataset': self.get_config_value('tempDataset')
        }
```

###Variables

Variables are variables you can define that are accessible just by calling get_variable_value('name') on each task.

var.configuration.**&lt;config&gt;**.**&lt;variable&gt;**

Example:

```
var.configuration.cfgexample.foo=bar
```

All the **luigi-gcloud** base tasks have the get_variable_value.

```python
class FlyingPigs(DataProcPigTask):

    def variables(self):
        return {
            'var1': self.get_variable_value('foo')
        }
```

In some rare cases you need access to these variables from outside your task. You can get the variables from the current loaded configuration using the internal get method. Make sure to use **var** as the service parameter: 

```python
get_default_client().get("var", "foo")
```
