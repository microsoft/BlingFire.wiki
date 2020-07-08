In this small tutorial we illustrate the importance of good tokenization model for multi-lingual texts.

First thing first lets follow the steps [here](https://fasttext.cc/blog/2017/10/02/blog-post.html) install FastText, download training data, create valid.txt , train.txt and train our baseline model.

```
~/fastext$ wc -l train.txt valid.txt 
  8379309 train.txt
    10000 valid.txt
  8389309 total

~/fastext$ fasttext supervised -input train.txt -output langdetect -dim 16

~/fastext$ fasttext test langdetect.bin valid.txt
N	10000
P@1	0.96
R@1	0.96

```


