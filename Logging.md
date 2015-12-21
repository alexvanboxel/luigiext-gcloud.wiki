




![Logging to Cloud Logging](https://storage.googleapis.com/iotope-assert/luigi-gcloud-wiki/logging.png)



```
DEBUG luigi-gcloud : SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
DEBUG luigi-gcloud : SLF4J: Defaulting to no-operation (NOP) logger implementation
DEBUG luigi-gcloud : SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
DEBUG luigi-gcloud : Dataflow SDK version: 1.2.1
INFO  luigi-gcloud : Google Cloud DataFlow with job_id 2015-12-21_13_03_43-16686572338744562616 has name copypipeline-alexvanboxel-1221210341
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_RUNNING
INFO  luigi-gcloud : Google Cloud DataFlow job copypipeline-alexvanboxel-1221210341 is JOB_STATE_DONE
INFO  luigi-gcloud : Writing marker file gs://vex-eu-data/luigi-gcloud-examples/dump/2015/11/23/
```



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