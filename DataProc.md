# DataProc

## Pig

```python
class DataProcPigCopy(DataProcPigTask):
    day = luigi.DateParameter()

    def output(self):
        return GCSFlagTarget(self.day.strftime('gs://bucket/out/%Y/%m/%d'))

    def query_file(self):
        return "examples/queries/pig_foreach_example.pig"

    def name(self):
        return "pig-copy-${year}-${month}-${day}"

    def variables(self):
        return {
            # used in the script
            'in': self.day.strftime('gs://bucket/in/%Y/%m/%d'),
            'out': self.day.strftime('gs://bucket/out/%Y/%m/%d'),
            # used in the name customisation
            'year': self.day.strftime('%Y'),
            'month': self.day.strftime('%m'),
            'day': self.day.strftime('%d'),
        }
```