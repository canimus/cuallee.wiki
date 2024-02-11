# Worksheets

Working inside Snowflake, is the activity of running data quality checks using Snowflake Python Worksheets.

## Requirements
- `stage` under data schema in Snowflake
- `cuallee.whl` the wheel distribution from [PiPy index](https://pypi.org/project/cuallee/#files) with the latest version of `cuallee`
- `wheel_loader.py` a python script developed by the [Snowflake Labs](https://github.com/Snowflake-Labs/snowpark-extensions-py)
- `anaconda` dependencies added to your worksheet
- `warehouse` where to run the python worksheet

## Steps:
1. Make sure that you enabled and accept the Anaconda Python Packages terms and conditions under `Admin > Billing & Terms`
1. Select a schema in your Snowflake instance and create a `stage`, it does not matter if it is internal or external. Let's call it `DEMO_STAGE`
1. Proceed to the [PiPy index](https://pypi.org/project/cuallee/#files) and proceed to download the built distribution of `cuallee`. At the time of this writing the file available is: `cuallee-0.8.5-py3-none-any.whl`
1. Upload your `.whl` file into the `DEMO_STAGE` either via the `cli` or through the UI
1. Proceed to download the `wheel_loader.py` available [here](https://raw.githubusercontent.com/Snowflake-Labs/snowpark-extensions-py/main/extras/wheel_loader/wheel_loader.py)
1. Upload your `wheel_loader.py` file into the `DEMO_STAGE` either via the `cli` or through the UI
1. Create a new worksheet using the `+` sign in Snowflake Worksheets and select `Python Worksheet`
1. In the top left corner of your worksheet, select the database schema that contains the `DEMO_STAGE`
1. In the top right corner of your worksheet, don't forget to select the warehouse to be used to execute this worksheet
1. 

# Notebooks


