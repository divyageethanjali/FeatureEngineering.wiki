# Feature Engineering ICE 1

## Team Members

   - Soumya Bhandari
   - Divya Geethanjali
   - Amaanullah Shareef
   - Syed Araib Karim

## Code

### Creating Dataset

`import urllib.request,sys,time`

`from bs4 import BeautifulSoup`

`import requests`

`import pandas as pd`

`import bs4`

`import requests`

`def scrapWebPage(url):`
  `response = requests.get(url)`
  `if response is not None:`
    `html = bs4.BeautifulSoup(response.text, 'html.parser')`
   ` #title = html.select("#firstHeading")[0].text`
    `paragraphs = html.select("p")`
    `articleText = ""`
    `for para in paragraphs:`
        `articleText +=  para.text.strip('\n')`
        `#print (para.text)`
    `# just grab the text up to contents as stated in question`
    `#intro = '\n'.join([ para.text for para in paragraphs[0:5]])`
    `#print (intro)`
    `return articleText`

`alllinks = []`
`alllinks.append(scrapWebPage("https://en.wikipedia.org/wiki/Self-driving_car"))`
`alllinks.append(scrapWebPage("https://www.pnas.org/content/116/16/7684"))`
`alllinks.append(scrapWebPage("https://searchenterpriseai.techtarget.com/definition/driverless-car"))`

`alllinks.append(scrapWebPage("https://searchenterpriseai.techtarget.com/definition/driverless-car"))`
`alllinks.append(scrapWebPage("https://www.synopsys.com/automotive/what-is-autonomous-car.html"))`
`alllinks.append(scrapWebPage("https://www.which.co.uk/reviews/new-and-used-cars/article/driverless-cars-what-are-autonomous-vehicles-atNd01y1VaMn"))`

``import csv  ``
``def savingToDataframe(alllinks):``
  ``rows = []``
  ``fields = ["File_Name","Content","Category","Complete_Filename"]``
  ``for i in range(0, len(alllinks)):``
    ``Content = alllinks[i]``
    ``filename = "FileName_"+ str(i)``
    ``category = "tech"``
    ``Complete_Filename = filename``
    ``rows.append([filename, Content,category, Complete_Filename])``
  ``df = pd.DataFrame(rows, columns=fields)``
  ``print(df)``
  ``return df``

``df = savingToDataframe(alllinks)  ``

`df.head()`

_Output _

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/1.PNG)

`df.to_csv('dataset_file.csv', index=False)`

`#Assigning the column name to the dataset`

`import pandas as pd`

`fields = ["File_Name","Content","Category","Complete_Filename"]`

`df = pd.read_csv('dataset_file.csv', names=fields,header=0)`

`print(df)`

`df.head(6)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/2.PNG)

`df.tail(10)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/3.PNG)

`pip install vega==1.3`

## EDA Analysis

`#Importing libraries for EDA Analysis`

`import pandas as pd`

`import matplotlib.pyplot as plt`

`import pickle`

`import seaborn as sns`

`sns.set_style("whitegrid")`

`import altair as alt`

`# Code for hiding seaborn warnings`

`import warnings`

`warnings.filterwarnings("ignore")`

### Number of articles in each category

`#Creating bar chart from our dataset`

`bars = alt.Chart(df).mark_bar(size=50).encode(`
    `x=alt.X("Category"),`
    `y=alt.Y("count():Q", axis=alt.Axis(title='Number of articles')),`
    `tooltip=[alt.Tooltip('count()', title='Number of articles'), 'Category'],`
    `color='Category'`

`)`

`text = bars.mark_text(`
    `align='center',`
    `baseline='bottom',`
`).encode(`
    `text='count()'`
`)`

`(bars + text).interactive().properties(`
    `height=300, `
    `width=700,`
    `title = "Number of articles in each category",`
`)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/4.PNG)

### percentage of articles in each category

`df['id'] = 1`

`df2 = pd.DataFrame(df.groupby('Category').count()['id']).reset_index()`

`bars = alt.Chart(df2).mark_bar(size=50).encode(`
    `x=alt.X('Category'),`
    `y=alt.Y('PercentOfTotal:Q', axis=alt.Axis(format='.0%', title='% of Articles')),`
    `color='Category'`
`).transform_window(`
    `TotalArticles='sum(id)',`
    `frame=[None, None]`
`).transform_calculate(`
    `PercentOfTotal="datum.id / datum.TotalArticles"`
`)`

`text = bars.mark_text(`
    `align='center',`
    `baseline='bottom',`
    `#dx=5  # Nudges text to right so it doesn't appear on top of the bar`
`).encode(`
    `text=alt.Text('PercentOfTotal:Q', format='.1%')`
`)`

`(bars + text).interactive().properties(`
    `height=300, `
    `width=700,`
    `title = "% of articles in each category",`

### News length by catogery

`#displot showing the new length of the article`

`plt.figure(figsize=(12.8,6))`

`sns.distplot(df['News_length']).set_title('News length distribution');`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/5.PNG)

`#Calculating the statistics of the articles`

`df['News_length'].describe()`

`df_more10k = df[df['News_length'] > 10000]`

`len(df_more10k)`

_Output :_ 5

`df_more10k['Content'].iloc[0]`

_Output_ A self-driving car, also known as an autonomous vehicle (AV or auto), driverless car, or robo-car (robotic car),[1][2][3] is a vehicle that is capable of sensing its environment and moving safely with little or no human input.[4][5]Self-driving cars combine a variety of sensors to perceive their surroundings, such as radar, lidar, sonar, GPS, odometry and inertial measurement units.[1][4] Advanced control systems interpret sensory information to identify appropriate navigation paths, as well as obstacles and relevant signage.[4][6][7][8]Possible implementations of the technology include personal self-driving vehicles, shared robotaxis, connected vehicle platoons and long-distance trucking.[4] Several projects to develop a fully self-driving commercial car are in various stages of development. Waymo became the first service provider to offer robotaxi rides to the general public in a part of Phoenix, Arizona in 2020, while Tesla has said it will offer subscription-based "full self-drivin----

`plt.figure(figsize=(12.8,6))`

`sns.boxplot(data=df, x='Category', y='News_length', width=.5);`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/7.PNG)

`plt.figure(figsize=(12.8,6))`

`sns.boxplot(data=df_95, x='Category', y='News_length');`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/8.PNG)

`with open('News_dataset.pickle', 'wb') as output:`
    `pickle.dump(df, output)`

`with open('News_dataset.pickle', 'rb') as data:`
    `df = pickle.load(data)`

`df.head()`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/9.PNG)

