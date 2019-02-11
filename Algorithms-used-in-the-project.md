### We have used 3 algorithms. 

1. CountVectorizer
2. Random Forest 
3. RegexTokenizer 

### CountVectorizer

CountVectorizer and CountVectorizerModel aim to help convert a collection of text documents to vectors of token counts. When an a-priori dictionary is not available, CountVectorizer can be used as an Estimator to extract the vocabulary, and generates a CountVectorizerModel. The model produces sparse representations for the documents over the vocabulary, which can then be passed to other algorithms like LDA.

During the fitting process, CountVectorizer will select the top vocabSize words ordered by term frequency across the corpus. An optional parameter minDF also affects the fitting process by specifying the minimum number (or fraction if < 1.0) of documents a term must appear in to be included in the vocabulary. Another optional binary toggle parameter controls the output vector. If set to true all nonzero counts are set to 1. This is especially useful for discrete probabilistic models that model binary, rather than integer, counts.

### Examples

Assume that we have the following DataFrame with columns id and texts:

![](https://github.com/dsp-uga/Team-Zentyal-P1/blob/master/images/CountVectorizerExample1.PNG)

each row in texts is a document of type Array[String]. Invoking fit of CountVectorizer produces a CountVectorizerModel with vocabulary (a, b, c). Then the output column “vector” after transformation contains:

![](https://github.com/dsp-uga/Team-Zentyal-P1/blob/master/images/CountVectorizerExample2.PNG)

Each vector represents the token counts of the document over the vocabulary.

![](https://github.com/dsp-uga/Team-Zentyal-P1/blob/master/images/CountVectorizerExample3.PNG)
