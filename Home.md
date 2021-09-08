# Welcome to the Feature-Engineering-CSCE-5222 wiki!

## Sai Kaushik Surampudi 
### Mail-id - SaiKaushikSurampudi@my.unt.edu
### Student id - 11521411



# ICE - 1 :  

### Given Task : 

a. Go to https://towardsdatascience.com/text-classification-in-python-dd95d264c802 and follow the article for text classification using python.

b. Gather data from online URLs related to autonomous cars ( In our case we took the articles regarding **Tesla** and **Waymo**).

### Approach : 
***

### **Gathering Data**: 


1. In order to generate the text data, we extracted articles from google news regarding ***Tesla*** and ***Waymo***. We used the Python ***Beautiful Soup*** and ***urllib.requests*** Library to scrape the google news webpage and extract these articles and store them in separate .txt files. The snippet of the code is as follows:

    #### Importing necessary libraries

    `import urllib.request`

    `from bs4 import BeautifulSoup`

    #### Retrieve the URL

    `urllib.request.urlretrieve("https://www.google.com/searchq?=tesla+autonomous+cars+google+news&rlz=1C1UEAD_enIN967IN967&sxsrf=AOaemvJ_jKVmLw2Zkw5RuNXhg5-TcGSw-g:1631125618479&source=lnms&tbm=nws")`

    #### Create a text file
    
    `file = open("001.txt","r")`
    `contents = file.read()`

    #### Extracting the data from the webpage using the Html parser

    `soup = BeautifulSoup(contents, 'html.parser')` 

    #### Traverse the paragraphs from soup

    `for data in soup.find_all("p"):`

          `sum = data.get_text()`

          `f.writelines(sum)`

     `f.close()`

### Output

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/Text%20file.png)


***


### **Dataset Creation**:

In order to convert the group of text files that we extract from various articles into a single .csv file, we use the R studio. Converting the text files as one single database (.csv) would help us perform Exploratory data analysis (EDA) on the data. The snippet of the code is as follows:




 


             