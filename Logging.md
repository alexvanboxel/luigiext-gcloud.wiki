# Logging Support

The luigi-gcloud extension has extensive logging support. It even has a build in Python logging handler for *Google Cloud Logging*, making it possible to route all standard Python logging to the Cloud Console.

![Logging to Cloud Logging](https://storage.googleapis.com/iotope-assert/luigi-gcloud-wiki/logging.png)

Because it's using the standard Python logging framework you can either log it to console, the Cloud Console, other handler, or multiple... 

```
DEBUG luigi-gcloud : SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
DEBUG luigi-gcloud : SLF4J: Defaulting to no-operation (NOP) logger implementation
DEBUG luigi-gcloud : SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
DEBUG luigi-gcloud : Dataflow SDK version: 1.2.1
INFO  luigi-gcloud : Google Cloud DataFlow with job_id 2015-12-21_13_03_43-16686572338744562616 has name copypipeline-alexvanboxel-1221210341
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_DONE
INFO  luigi-gcloud : Writing marker file gs://vex-eu-data/luigi-gcloud-examples/dump/2015/11/23/
```

Example logging.ini file

```ini
[loggers]
keys=root,luigiInterface,luigiGCloud

[handlers]
keys=consoleHandler,cloudLoggingHandler

[formatters]
keys=simpleFormatter

[logger_root]
level=WARNING
handlers=consoleHandler

[logger_luigiInterface]
level=INFO
handlers=cloudLoggingHandler,consoleHandler
qualname=luigi-interface
propagate=0

[logger_luigiGCloud]
level=DEBUG
handlers=cloudLoggingHandler,consoleHandler
qualname=luigi-gcloud
propagate=0

[handler_consoleHandler]
class=StreamHandler
level=DEBUG
formatter=simpleFormatter
args=(sys.stdout,)

[handler_cloudLoggingHandler]
class=luigi_gcloud.log.CloudLoggingHandler
level=DEBUG
args=()

[formatter_simpleFormatter]
format=%(levelname)-8s %(name)-18s : %(message)s
```

Feed it to luigi before starting the workflow. Important: setup you're logging interface **AFTER** you authorised by loading the default client!

```Python
from luigi.interface import setup_interface_logging
from luigi_gcloud.gcore import load_default_client

if __name__ == "__main__":
    load_default_client("examples", "examples")
    setup_interface_logging('examples/logging.ini')
    luigi.run()
```
