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
## Row-Based Analysis vs. Column-Based Analysis

For existing pandas DataFrames, analyzers can operate on an entire column at a time. For csv, json, or other data sources, these will have to operate row-wise, meaning that as the data is analyzed, a single value at a time is passed to each analyzer.

Possible problems: It's possible that even single rows can be huge, so those cases should be considered.
   Idea: have some maximum size to read in. Fetch rows until that size is hit and then pass those rows to the analyzers. Then go back for more. Repeat until the entire file is read in.

## Drivers

Driver take DataFrame, a Profile, and Analyzers.
Run analyzers over all columns of the DF.
Updates the profile, stores a json/yaml profile output file. Eventually, we'll probably want to have this store everything in memory.

For now, assume data fits in memory. Later, can operate in chunks.

## Data Sources???
For now, assume that we're operating on an existing pandas DataFrame.
Later, we can have different types of datasources (csv, json, sql, etc.).

## Analyzer

There will be a base analyzer class. 

BaseAnalyzer > NumericAnalyzer(BaseAnalyzer) > PandasNumericAnalyzer(NumericAnalyzer) ???

class NumericAnalyzer(BaseAnalyzer, ABC):
    def check_positive():
        raise NotImplementedError()

    def mean():
       ... 
Numeric methods:
* means
* variance
* positivity
* number of nulls
* integerness/floatness


The analyzers will generate a profile. Each analysis method should be able to take an existing profile, a new chunk of data, and return an updated profile.

Note: For numeric variables, we'll want to keep up with means and variances. These are both possible to do from batches and then combine together. (Someone on reddit says it's possible: https://www.reddit.com/r/AskStatistics/comments/hzbi85/calculate_variance_for_a_larger_set_based_on/).

## Profiles
For now, a profile will be a Pydantic BaseClass object. For each type of analyzer, have a field that is a profile object.

Each column has a CoreProfile, a Pydantic BaseClass whose fields correspond to different types of data. 

NumericProfile
n # number of observations
mean # incremental mean
variance # incremental variance

## Cumulative Run Possibilities/Ideas ?
## Analyzers (CSV, JSON, PANDAS DATAFRAME, TABULAR, ..more??)


# Features



# Coding Practices