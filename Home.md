`from bs4 import BeautifulSoup`

The beautifulsoup is used for cleaning of the words from a given set 

`import urllib.request`

It is used to call the URL

`import matplotlib.pyplot as pieplot`

The graph is ploted by the use of this function

`from nltk.corpus import stopwords`

stop words are words that are generally not needed for doing the visualising in the NLP

`response = urllib.request.urlopen('https://blogs.nasa.gov/commercialcrew/category/spacex/')`

The urllib.request.urlopen is used to open or crawl the targetted webpage

`soup = BeautifulSoup(html,"html5lib")`

in the soup variable in the above, the html word is removed from the extracted resulted text from the web page

`text = soup.get_text(strip=True)`

It helps to split the text as words 

`clean_tokens = tokens[:]`

print(clean_tokens)

`tokens = [t for t in text.split()]`

Helps to split by word by word

`if token in stopwords.words('english'):`

To filter the words only in English

`freq = nltk.FreqDist(new_token)`

To count the words using Frequency Distribution

`freq.plot(10, cumulative=False)`

Used tO plot the graph 

`bar_freq = {i:j for i,j in freq.items() if j > 30}`

For different virtualization, I used a bar graph

`plt.bar(bar_freq.keys(), bar_freq.values())`

To display the values and keys in the graph