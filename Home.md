# Welcome to the Feature-Engineering-CSCE-5222 wiki!

## Sai Kaushik Surampudi 
### Mail-id - SaiKaushikSurampudi@my.unt.edu
### Student id - 11521411



## ICE - 1 :  

### Given Task : 

a. Go to https://towardsdatascience.com/text-classification-in-python-dd95d264c802 and follow the article for text classification using python.

b. Gather data from online URLs related to autonomous cars ( In our case we took the articles regarding **Tesla** and **Waymo**).

c. Perform the model training on the dataset that we created. 

### Approach : 
***

### **Gathering Data**: 


1. In order to generate the text data, we extracted articles from google news regarding ***Tesla*** and ***Waymo***. We used the Python ***Beautiful Soup*** and ***urllib.requests*** Library to scrape the google news webpage and extract these articles and store them in separate .txt files. The snippet of the code is as follows:

#### Beautiful Soup: 

Web scraping or web data extraction is a process used to collect large data from websites. We can extract most of the data from a particular website. The data collected can be stored in a structured format for further analysis. ****Beautiful Soup**** is a python library for parsing structured HTML data. In order to use the library, we need to begin with installing the necessary packages:

`pip install pandas`

`pip install requests`

`pip install BeautifulSoup4`


#### Importing necessary libraries

    import urllib.request

    from bs4 import BeautifulSoup

#### Retrieve the URL

    urllib.request.urlretrieve("https://www.google.com/searchq?=tesla+autonomous+cars+google+news&rlz=1C1UEAD_enIN967IN967&sxsrf=AOaemvJ_jKVmLw2Zkw5RuNXhg5-TcGSw-g:1631125618479&source=lnms&tbm=nws")

#### Create a text file
    
    file = open("001.txt","r")
    contents = file.read()

#### Extracting the data from the webpage using the Html parser

    soup = BeautifulSoup(contents, 'html.parser') 

#### Traverse the paragraphs from soup

    for data in soup.find_all("p"):

          sum = data.get_text()

          f.writelines(sum)

     f.close()

### Output

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/Text%20file.png)


***


### **Dataset Creation**:

In order to convert the group of text files that we extract from various articles into a single .csv file, we use the R studio. Converting the text files as one single database (.csv) would help us perform Exploratory data analysis (EDA) on the data. The snippet of the code is as follows:

#### R Studio:

R studio is one of the Integrated Development Environment (IDE) for programming in R. R is a programming language for statistical computing and graphics. The R Studio Desktop is a complete desktop application that comes with all the necessary packages installed. 

#### Important Packages: 

We need three important packages namely, **readtext**, **magrittr**,and **dplyr**.

We can install the above packages by entering the following code onto the R terminal:

`install.packages("readtext",dependencies = T)`

`install.packages("magrittr")`

`install.packages("dplyr")`

#### Importing the libraries

`library(magrittr)`

`library(dplyr)`

`library(readtext)`

#### Cleaning the environment
 
`rm(list = ls())`

After cleaning the environment, we begin to read every folder and create the final data frame. The final dataset is saved and loaded. The loaded dataset is saved to .csv format. This .csv file contains all the data arranged into three different columns:

 a. **Article number**

 b. **Content**

 c. **Category**

***
### **Exploratory Data Analysis**

Exploratory Data Analysis ( EDA ) is a data analysis approach that helps to maximize the insight into a data set, uncover underlying structure, extract important variables, detect outliers and determine the optimal factor settings. EDA helps in developing key aspects in our dataset. 

In our case, we took a dataset of 40 articles relating to Tesla and Waymo (20 Each). All these text articles are combined into a single data frame named: **News_dataset3.csv**

This data frame consists of all the data regarding Tesla and Waymo's News articles. 

We used the pandas, matplotlib, altair, and pickle libraries that are available in python in order to analyse the data. 

We can install these packages using the **pip** keyword and import them later on using the **import** keyword.

`pip install pandas`

`pip install matplotlib`

`!conda install -c conda-forge altair`

#### Importing Libraries:

    import pandas as pd

    import matplotlib.pyplot as plt

    import seaborn as sns

    import pickle

    import altair as alt

#### loading the dataset
 
    df = pd.read_csv('~/path_to_/News_dataset3.csv')

#### Checking news length by category

    df['News_length'] = df['Content'].str.len()
 
    plt.figure(figsize = (12.8,6)
 
    sns.distplot(df['News_Length']).set_title('News length distribution')









 


             