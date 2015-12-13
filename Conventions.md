## Variables

If a task can have variables you need to specify them in the variable method:

```python
class ATaskWithVariables(DataProcPigTask):
    day = luigi.DateParameter()

    def variables(self):
        return {
            'in': self.day.strftime('gs://bucket/in/%Y/%m/%d'),
            'out': self.day.strftime('gs://bucket/out/%Y/%m/%d'),
            'year': self.day.strftime('%Y'),
            'month': self.day.strftime('%m'),
            'day': self.day.strftime('%d'),
        }
```

## Config values

[[Configuration]]

```python
self.get_config_value('tempDataset', 'a default')
```

```python
self.get_variable_value('var', 'a default')
```

```python
get_default_client().get("var", "foo")
```




