# DataProc


```python
class DataProcPigCopy(DataProcPigTask):
    day = luigi.DateParameter()

    def output(self):
        return target.storage_mail(self.day, 'dp').gcs

    def query_file(self):
        return "examples/queries/pig_foreach_example.pig"

    def name(self):
        return "pig-copy-${year}-${month}-${day}"

    def variables(self):
        return {
            # used in the script
            'in': target.storage_mail_path(self.day).path,
            'out': target.storage_mail(self.day, 'dp').path,
            # used in the name customisation
            'year': self.day.strftime('%Y'),
            'month': self.day.strftime('%m'),
            'day': self.day.strftime('%d'),
        }
```