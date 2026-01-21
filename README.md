# Update:

I've added an additional notebook and a similar review of functionalities using [Polars](https://pola.rs/).

# Crash Course Pandas

This repository contains the notebooks of the intensive course that I taught for six weeks in 2018. The intention was to study the "idiomatic Pandas", but first we reviewed topics about Python and Numpy,and then focus on the understanding and preparation of data (following the CRISP-DM methodology).

Later, I will share more notes on more topics that I consider relevant, unfortunately we could not review them.

## Notebook and description:
 
 ## Pandas 
* [Basic Programming in Python and Basic topic of Numpy](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_1_.ipynb): A review of Python and its data structures (dictionaries, lists, tuples, sets). Regarding NumPy, we will cover everything from the basics (vectors and matrices) to specific operations (broadcasting, matrix operations, vectorization, etc.).

* [Pandas and the environment in Jupyter Notebook](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_2.ipynb): 

In the first part, we examined Pandas and their objects (DataFrames and Series, and their functionalities), we also saw aspects of Jupyter's functionalities, such as the magic commands and the operation of the notebook.

* [DataFrames and Series / Relation between SQL and Pandas 1](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_3.ipynb): We reviewed many ways to create DataFrames and Series, and aspects of the operation with them and each other. With examples, we examined the relationship between basic queries in SQL but using Pandas.

* [Pipeline/Relation between SQL and Pandas 2 / GroupBy and Pivot Tables](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_4.ipynb): We encouraged the use of Pipeline in Pandas step by step with examples. Later, we explored the GropuBy operation on DataFrames and made examples. Finally, we finished reviewing the basic queries in SQL but in Pandas. 

* [Methods in Pandas/ Merges and Joins/ Structure of the Data Analysis Project](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_5.ipynb): Previously in other lessons, we used some methods in DataFrames. In this notebook we explored the most useful methods on DataFrames with the intention of working with pipeline. I briefly mentioned something about merge, join, concat and addend, but I showed many examples of how we could work with pipelines and visualizations.

* [Two Data Analysis mini-projects](https://nbviewer.jupyter.org/github/dlegor/Crash_Course_Pandas/blob/master/Notebooks/Lesson_6.ipynb): In this last notebook we made two mini-projects of Data Analysis. We did it using the knowledge from the previous lesson. We also reviewed the topics covered in this course and commented on the omitted topics. For the first mini-project, we estimated some models to see the possible problems in an Machine Learning project.

* [Categories and strings in Pandas.]
* [Tidy Dataframes.]
* [Time Series in Pandas.]
* [Brief introduction in Dask.]
* [Creacio de Dashboard]

  ## Polars

## Next Topics:
* Categories and strings in Pandas.
* Tidy Dataframes.
* Time Series in Pandas.
* Brief introduction in Dask.

## Note:
* Each lesson is available in English and Spanish. If the file name ends in *_sp*, it means it's the Spanish version, and if it ends in *_en*, it means it's the English version.

* You can run these notebooks in Colaboraty, on that platform the course was taught.

## Environment

Follow these instructions to create the minimum environment necessary to run these notebooks locally.
    1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/)
    2. Create the environment with this command:
        ~~~bash
        uv venv crash_course --python 3.9
        ~~~
    3 Install the libraries:
        ~~~bash
        source crash_course/bin/activate
        uv pip install -r requirements.txt
        ~~~
    4 Run jupyterlab locally
    
### Comment or suggestion you can write to me.

