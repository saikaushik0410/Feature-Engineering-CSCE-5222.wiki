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

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/EDA%201.png)

As we can see from the above distribution plot, the majority of the articles are around the range of 1500 to 4000 words. 

#### Box plot 

Box plot helps us analyze individually the categories that we have in the data. In our case, we have Tesla and Waymo. The box plot shows about the length of the article on an average for both Tesla and Waymo 

    plt.figure(figsize = (12.8,6)
    
    sns.boxplot(data = df, x = ' Category', y = 'News_length', width = .5)

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/EDA%202%20.png)

The above figure shows the distribution of both categories of articles and their respective News Lengths.

After analysing the data and the box plot is plotted for articles with news_length < quantile_95

    plt.figure(figsize = (12.8,6)
    
    sns.boxplot(data = df_95, x = ' Category', y = 'News_length', width = .5)

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/EDA%203.png)

Later we save the dataset and proceed to the Feature Engineering section. The dataset is stored in the form of a pickle 

       with open('News_dataset.pickle', 'wb') as output:
       
           pickle.dump(df,output)

***

### Feature Engineering 

In this section, we need to create features from the raw text so that we can train the machine learning models. There are four main steps:

#### **1. Text Cleaning and preparation**

**1.1 Special character cleaning**

The following characters are cleaned and removed:\r, \n,  \, "

For **\r** and **\n**:

     df['Content_Parsed_1'] = df['Content'].str.replace("\r", " ")
   
     df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("\n", " ")
  
     df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("    ", " ")


**1.2 Uppercase/Downcase**

We will downcase the texts because we want, for example, Self Driving and self-driving are the same words.

     df['Content_Parsed_2'] = df['Content_Parsed_1'].str.lower()

**1.3 Punctuations**

     punctuation_signs = list("?:!.,;")

     df['Content_Parsed_3'] = df['Content_Parsed_2']

     for punct_sign in punctuation_signs:

         df['Content_Parsed_3'] = df['Content_Parsed_3'].str.replace(punct_sign, '')

**1.4 Possessive pronouns**

     df['Content_Parsed_4'] = df['Content_Parsed_3'].str.replace("'s", "")

**1.5 Stemming and Lemmatization**
   

     nltk.download('punkt')
     
     print("------------------------------------------------------------")
    
     nltk.download('wordnet')

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/Feat%201.png)

     wordnet_lemmatizer = WordNetLemmatizer()

     nrows = len(df)

     lemmatized_text_list = []

     for row in range(0, nrows):
    
        **Create an empty list containing lemmatized words**
          lemmatized_list = []
    
        **Save the text and its words into an object**
          text = df.loc[row]['Content_Parsed_4']
          text_words = text.split(" ")
  
        **Iterate through every word to lemmatize**
          for word in text_words:
          lemmatized_list.append(wordnet_lemmatizer.lemmatize(word, pos="v"))
        
        **Join the list**
          lemmatized_text = " ".join(lemmatized_list)
    
        **Append to the list containing the texts**
          lemmatized_text_list.append(lemmatized_text)


**1.5 Stop Words**

    stop_words = list(stopwords.words('english'))
 
    stop_words[0:10]

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/feat2%20.png)
    

**2. Label Coding**

Here we will create a dictionary with label codification:

    category_codes = {
    'Tesla': 0,
    'Waymo': 1,
     }

    ** Category mapping**
    df['Category_Code'] = df['Category']
    df = df.replace({'Category_Code':category_codes})

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/feat%203.png)


**3. Train-Test Split**

We will set apart a test set to prove the quality of our models. We'll do Cross-Validation in the train set in order to tune the hyperparameters and then test performance on the unseen data of the test set.

    X_train, X_test, y_train, y_test = train_test_split(df['Content_Parsed'], 
                                                    df['Category_Code'], 
                                                    test_size=0.25, 
                                                    random_state=8)

Since we don't have many observations (only 2.225), we'll choose a test set size of 15% of the full dataset.
    

**4. Text Representation**

For this portion, we use the TF-IDF Vectors as features

We have to define the different parameters:

     **Parameter election**

     ngram_range = (1,2)
     
     min_df = 10
     
     max_df = 1.
    
     max_features = 300

We chose these values as first approximation.

    tfidf = TfidfVectorizer(encoding='utf-8',
                        ngram_range=ngram_range,
                        stop_words=None,
                        lowercase=False,
                        max_df=max_df,
                        min_df=min_df,
                        max_features=max_features,
                        norm='l2',
                        sublinear_tf=True)
                        
    features_train = tfidf.fit_transform(X_train).toarray()

    labels_train = y_train

    print(features_train.shape)

    features_test = tfidf.transform(X_test).toarray()

    labels_test = y_test

    print(features_test.shape)

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/feat%204.png) 

***

### Model Training

We used the Random Forest Classifier as the Machine learning model to train our dataset. We need modules such as NumPy, sklearn, matplotlib, seaborn, and pandas

To install sklearn

    pip install -U scikit-learn

After loading the data using pandas, we perform Cross-Validation for Hyperparameter Tuning.

There are many parameters that are present in the Random Forest Classifier that we can tune. We need to tune six important parameters which are:

 1. n_estimators: number of trees in the forest

 2. max_features: maximum number of features for splitting a node 

 3. max_depth = max number of levels in each decision tree

 4. min_samples_split = min number of data points placed in a node before the node is split

 5. min_samples_leaf = min number of data points allowed in a leaf node

 6. bootstrap = method for sampling data points (with or without replacement)

**Random Search Cross-Validation**
  
    **n_estimators
    n_estimators = [int(x) for x in np.linspace(start = 200, stop = 1000, num = 5)]

    **max_features
    max_features = ['auto', 'sqrt']

    **max_depth
    max_depth = [int(x) for x in np.linspace(20, 100, num = 5)]
    max_depth.append(None)

    **min_samples_split
    min_samples_split = [2, 5, 10]

    **min_samples_leaf
    min_samples_leaf = [1, 2, 4]

    **bootstrap
    bootstrap = [True, False]

    **Create the random grid
    random_grid = {'n_estimators': n_estimators,
               'max_features': max_features,
               'max_depth': max_depth,
               'min_samples_split': min_samples_split,
               'min_samples_leaf': min_samples_leaf,
               'bootstrap': bootstrap}

    pprint(random_grid)
    
![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%201.png)

Now we will perform Random Search:

     **First create the base model to tune
     rfc = RandomForestClassifier(random_state=8)

    **Definition of the random search
    random_search = RandomizedSearchCV(estimator=rfc,
                                   param_distributions=random_grid,
                                   n_iter=50,
                                   scoring='accuracy',
                                   cv=3, 
                                   verbose=1, 
                                   random_state=8)

     **Fit the random search model
    random_search.fit(features_train, labels_train)

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%202.png)

After the best hyperparameters resulting from the Random Search, we got a final mean accuracy of the model as
 
    **63.33% **            

**Grid Search Cross-Validation**

After doing the same thing as a random search, we can change the hyperparameters and the mean accuracy of the model increased to 

    **66.66%**

**Training Accuracy** 

As we took a very small dataset, we got the wrong accuracies. 
  
    ![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%203.png)

**Testing Accuracy**

   ![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%204.png)

**Classification Report**
 
   ![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%205.png)

**Confusion Matrix**

   aux_df = df[['Category', 'Category_Code']].drop_duplicates().sort_values('Category_Code')

   conf_matrix = confusion_matrix(labels_test, rfc_pred)

   plt.figure(figsize=(12.8,6))

   sns.heatmap(conf_matrix, 
            annot=True,
            xticklabels=aux_df['Category'].values, 
            yticklabels=aux_df['Category'].values,
            cmap="Blues")

   plt.ylabel('Predicted')

   plt.xlabel('Actual')

   plt.title('Confusion matrix')

   plt.show()

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%206.png)

### Final Model Testing 

![](https://github.com/saikaushik0410/Feature-Engineering-CSCE-5222/blob/main/wiki_images/mod%207.png)

***

Looking forward to further increase the accuracy by adding more articles and making it more complex.
   