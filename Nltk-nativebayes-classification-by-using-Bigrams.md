<h1>Sentiment Analysis with Nltk nativebayes classification by using Bigrams</h1>

<p>We will use Python&#39;s Nltk library for machine learning to train a text classification model.</p>

<p>Following are the steps required to create a text classification model in Python:</p>

<ol>
	<li>Import the library</li>
	<li>Importing The movie_reviews dataset&nbsp;</li>
	<li>Training and Test Sets</li>
	<li>Training Text Classification Model and Evaluating The Model</li>
</ol>
<h2>Importing Libraries</h2>

<p>Execute the following script to import the required libraries:</p>

<p>import nltk<br />
from nltk.corpus import movie_reviews<br />
from nltk.classify import NaiveBayesClassifier<br />
import nltk.classify.util as util<br />
from nltk.collocations import BigramCollocationFinder as BCF<br />
from nltk.metrics import BigramAssocMeasures<br />
import itertools</p>

<h2>Importing The movie_reviews dataset&nbsp;</h2>

<p>Execute the following script for importing movie_reviews dataset</p>

<p>&nbsp; &nbsp; pid = movie_reviews.fileids(&#39;neg&#39;)<br />
&nbsp; &nbsp; nid = movie_reviews.fileids(&#39;pos&#39;)</p>

<p>&nbsp; &nbsp; prev = [(features(movie_reviews.words(fileids = id)), &#39;positive&#39;) for id in pid]<br />
&nbsp; &nbsp; nrev = [(features(movie_reviews.words(fileids = id)), &#39;negative&#39;) for id in nid]</p>

<p>&nbsp; &nbsp; ncutoff = int(len(nrev)*3/4)<br />
&nbsp; &nbsp; pcutoff = int(len(prev)*3/4)</p>
