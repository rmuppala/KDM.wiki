## [Link to source code](https://github.com/rmuppala/KDM/tree/master/Lab2)

# Name : Trinadha Rajeswari Muppala, Class Id: 7


1 : Find out total number of words in the document , total number of words in wordnet, total number of each POS


Function to do lemmatization and POS from coreNLP. Create List with both lemmatized word and POS

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/1_2.JPG)

Code to read all the abstracts from the folder, lemmatize each word, get POS, check if word exist in Word2Net and find out corresponding word count

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/1_1.JPG)

Word count for the words exist in wordnet, if word not exist then word count is zero

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/wordnetOut.JPG)

Pos count output

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/posout.JPG)

word count output

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/wordcount.JPG)

2 : Get TOP TF IDF words and word2vec synonyms

Read all the abstract files

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/2_1.JPG)

Find out top TF_IDF words and get synonyms from word2vec model

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/2_2.JPG)

Top TF_IDF words synonyms using word2vec


![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/2_2out.JPG)

3. Medical word statics , find synonyms for top TF IDF medical words

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/2_2out.JPG)


Get medical words from Bio portal 

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/3_0.JPG)

Find all the medical words and write those to file.  

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/3_1.JPG)


Medical words file output:

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/3_1out.JPG)

Read medical words file, Broad cast all the medical words and get the list of TF_IDF in the medical list get Top TFIDF word2vec synonyms

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/3_2.JPG)

Output of TOP_TF_IDF Medical words word2vec synonyms

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/3_2out.JPG)


4. Find ontology of the Top TFIDF words.  Ontology saved to the medical words list file get the ontology for matching top TF_IDF word


![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/4_1.JPG)

Onlogy 

![](https://github.com/rmuppala/KDM/blob/master/Lab2/Documentation/ontology.JPG)





