# Ideas


Base Analysis Class
```python

from pydantic import BaseModel
from typing import Callable

def field_analysis_method(fn: Callable, *args, **kwargs) -> Callable:
    def fn_new(*args, **kwargs):
        fn(*args, **kwargs)
    return fn_new


class BaseFieldAnalysis(BaseModel):
    @classmethod
    def run_analysis(cls, *args, **kwargs):
        < here is some logic to parse the existing analysis methods and order them correctly and run them on each field of each record of the data >

    @classmethod
    def base_logic(cls, *args, **kwargs):
        < do some core stuff here >

   @classmethod
   def final_analysis(cls...) -> List[AnalysisObjs]:
       < generate final analysis of analysis objects to pass to synthetic data generator >
   etc....

class NumericFieldAnalysis(BaseFieldAnalysis):
    
    @analysis_method
    @classmethod
    def is_float()

    @analysis_method
    @classmethod
    def increment_mean(cls, existing_metadata_object: Some Immutable Object):
        < increment the mean for field in existing metadata object >


class FieldAnalysis(StringAnalysis, NumericAnalysis, BoolAnalysis, ....)
    < some overarching methods >



class BaseAnalysisObject(BaseModel):
    < contain     
{"str_cnt": <number of times data showed up as string>, "bool_cnt" ...}
{"str_data" {"cnt": .., "datetime": {"cnt": .., "format".., min/max.. anything else...}, "catsable_"}

    kind of information >
```

## Cumulative Run Possibilities/Ideas ?
## Analyzers (CSV, JSON, PANDAS DATAFRAME, TABULAR, ..more??)


# Features



# Coding Practices