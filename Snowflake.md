# Worksheets

Working inside Snowflake, is the activity of running data quality checks using Snowflake Python Worksheets.

## Requirements
- `stage` under data schema in Snowflake
- `cuallee.whl` the wheel distribution from [PiPy index](https://pypi.org/project/cuallee/#files) with the latest version of `cuallee`
- `wheel_loader.py` a python script developed by the [Snowflake Labs](https://github.com/Snowflake-Labs/snowpark-extensions-py)
- `anaconda` dependencies added to your worksheet
- `warehouse` where to run the python worksheet

## Steps
1. Make sure that you enabled and accept the Anaconda Python Packages terms and conditions under `Admin > Billing & Terms`
1. Select a schema in your Snowflake instance and create a `stage`, it does not matter if it is internal or external. Let's call it `DEMO_STAGE`
1. Proceed to the [PiPy index](https://pypi.org/project/cuallee/#files) and proceed to download the built distribution of `cuallee`. At the time of this writing the file available is: `cuallee-0.8.5-py3-none-any.whl`
1. Upload your `.whl` file into the `DEMO_STAGE` either via the `cli` or through the UI
1. Proceed to download the `wheel_loader.py` available [here](https://raw.githubusercontent.com/Snowflake-Labs/snowpark-extensions-py/main/extras/wheel_loader/wheel_loader.py)
1. Upload your `wheel_loader.py` file into the `DEMO_STAGE` either via the `cli` or through the UI
1. Create a new worksheet using the `+` sign in Snowflake Worksheets and select `Python Worksheet`
1. In the top right corner of your worksheet, don't forget to select the warehouse to be used to execute this worksheet
1. In the top left corner of your worksheet, select the database schema that contains the `DEMO_STAGE`
1. Next to the schema selection, and the settings drop down menu, press on the packages drop-down menu
1. `2` tabs will be available: __Anaconda Packages__ and __Stage Packages__
1. In the __Anaconda Packages__ add the following library dependencies required by `cuallee`:
    1. `colorama==0.4.6`
    1. `pandas==1.5.3`
    1. `pygments==2.15.1`
    1. `requests==2.31.0`
    1. `toolz==0.12.0`
    1. `snowflake-snowpark-python==1.11.1`
1. In the __Stage Packages__ add the following library dependencies to use `cuallee`:
    1. `@demo_stage/cuallee-0.8.5-py3-none-any.whl` 
    1. `@demo_stage/wheel_loader.py` 
1. After completing the package setup for both Anaconda and Stage, the added libraries should appear under the bottom of the drop-down inside the __Installed Packages__
1. At this point you are ready to go! below a snippet to test the use of `cuallee` inside Snowflake

```python
# cuallee 
# checks inside snowflake demo

import snowflake.snowpark as snowpark
import wheel_loader

def main(session: snowpark.Session): 
    
    # Your code goes here, inside the "main" handler.
    wheel_loader.load('cuallee-0.8.5-py3-none-any.whl')
    from cuallee import Check, CheckLevel, Control
    check = Check(CheckLevel.WARNING, "Custom", session=session)
    
    tableName = 'snowflake_sample_data.tpch_sf100.lineitem'
    dataframe = session.table(tableName)
    check.is_greater_than("L_QUANTITY", 2)
    check.is_legit("L_COMMENT")

    # Return value will appear in the Results tab.
    return Control.completeness(dataframe, session=session).union(check.validate(dataframe))

```


# Notebooks

## Requirements
- `pip install cuallee`
- `pip install cuallee[snowpark]` or `pip install snowflake-snowpark-python`
- Set environment variables to start a session
    - `SF_ACCOUNT` obtained by clicking into the bottom left part of your snowflake account and selecting `Copy account url`
    - Then remove the `https://` part and also the `snowflakecomputing.com` part of the URL
    - It should end up in something like this: `SF_ACCOUNT=1234567.region-name.cloud`
    - `SF_USER` your snowflake username
    - `SF_PASSWORD` your snowflake password
    - `SF_ROLE` your snowflake role i.e. `ACCOUNTADMIN`
    - `SF_WAREHOUSE` your designated warehouse for running data quality checks i.e. `COMPUTE_WH` 
    - `SF_DATABASE` your database selection for running checks i.e. `SNOWFLAKE_SAMPLE_DATA`


## Demo
- [Google Colab Example](https://colab.research.google.com/drive/1WW3BH79yD0d9r-Ql7KoDt27QT5__6c8w?usp=sharing)