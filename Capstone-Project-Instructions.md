# Capstone Project

The primary goal of this course is to equip you with skills to manipulate and integrate different data types and to introduce basic machine learning tools to address problems in oceanography. As part of the course, you will undertake an independent project which relates directly to your MS/PhD research. For your project, you will develop a machine learning model to predict values of a target variable that is challenging to measure directly over large areas or at high spatial/temporal resolution. Your model will utilise a set of other, easier to measure (or model) variables to predict your target variable. It is generally a good idea for these other variables to be quantities that are easier to measure directly or remotely than your target variable, or commonly produced as ocean circulation model output (some examples might be SST, salinity, chlorophyll, sea level). 

Your project should utilise data from a range of sources, including at least one outside source (i.e. not directly collected by you). I also expect to see some sensitivity analysis of models and model parameters to justify your ultimate choice of model algorithm and structure.

## Components of the capstone project
You will each create a github repository for your course project. The project is broken down into the following elements which will build towards your final project report.

<! ---

### 1. Project Plan 
(10 points, due **Monday 30th March**)

Write up a 1-2 page project plan that will include:
* a short paragraph explaining the background to your problem.
* a description of what your target variable is, and an explanation of why you need to build a model to estimate it.
* a list of the other variables you will use to estimate your target.
* a description of the datasets that you will use. 
* some thoughts on how this project will feed into, and hopefully benefit, your thesis research. 

### 2. Exploratory Data Analysis 
(20 points, due )

Create a Jupyter notebook to perform exploratory data analysis for all of the different data types that you intend to use for your project. You should determine and describe with appropriate figures (don't forget axis labels, units, titles, etc...) and short paragraphs of text:
* a clear description of each data type with information on how to access it. If it's your own data, just state that, if you have accessed the data from some other source provide enough information for someone else to access it.
* the spatial and temporal coverage of each of your data types.
* the level of overlap in coverage and resolution of your different data types.

---!>

### 1. Project Repository on GitHub
(15% total course grade, due **Friday 14th April**)

All of your code should be clearly organised in your project github repository. As a general guideline, you should provide sufficient background information and commenting in your repository and code for someone to replicate your analysis. Some specific requirements:
* your repository **must** include a README that gives an overview of the project, instructions for using the code, and enough information to allow the user to access the data you used (this can be in an external shared folder, just make sure that you give me access!).
* you should include either a `requirements.txt` or `environment.yml` file with the relevant package/version information.
* your code should be adequately commented, including descriptions of key variables.
* don't forget to list which version of python the code is written in as well as any and all packages you have used.

### 2. Class presentation
(15% total course grade, days assigned during final week of semester)

### 3. Project Report
(20% total course grade, due **Friday 21st April**)

You will write up the results of your project as a final project report. Please treat this as you would a research paper, including: 
* abstract
* introduction
* data and methods
* discussion 
* conclusions. 

Be sure to properly reference the relevant literature.
The project report should be submitted as a pdf document using the following formatting: 
* 11-12 pt font
* single spaced lines
* include line and page numbers
* figures and tables may be in line with the text and must include a title.
