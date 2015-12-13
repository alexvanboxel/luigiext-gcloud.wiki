The configuration of the luigi-gcloud plugs in to the config mechanism of luigi. Luigi reads all its config values out of one file:  

```
/etc/luigi/client.cfg
```

But luigi-gcloud does support multiple configurations into the single config file. It uses a certain format to define it's values:

||Format||Description||
|---|---|
|api.project.<project>.<variable>=<value>|Core project variable, like project name, authentication method.|
|<service>.configuration.<config>.<variable>|service|
|var.configuration.<config>.<variable>|variable|

```python
if __name__ == "__main__":
    setup_interface_logging('examples/logging.ini')
    load_default_client("examples", "examples")
    luigi.run()
```

```
[gcloud]
api.project.examples.auth.method=default
api.project.examples.number=0000000000000
api.project.examples.id=my-project-name
api.project.examples.staging=gs://bucket/staging/
```

