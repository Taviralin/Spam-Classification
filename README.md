# Spam-Classification

### Background

Spam classification is a Data Science modelling challenge. It is part of the spam filtering engine, which is commonly applied upon email servers, social media posts etc. The input to such model is text-based, and the model outputs the likelihood of a message being spam.

The dataset used for this assignment contains spam (‘spam’) and non-spam (‘ham’) text messages collected from difference sources. Here is the description from the UCI archive.

The raw text data contains one message per line, along with its ham/spam marker. e.g.

[ham] What you doing?how are you?
[ham] Ok lar… Joking wif u oni…
[ham] dun say so early hor… U c already then say…
[spam] FreeMsg: Txt: CALL to No: 86888 & claim your reward of 3 hours talk time to use from your phone now! ubscribe6GBP/ mnth inc 3hrs 16 stop?txtStop
[spam] Sunshine Quiz! Win a super Sony DVD recorder if you canname the capital of Australia? Text MQUIZ to 82277. B
To make the life easier for you, we have processed the raw text files. The data spam.rda is a R data from that you can load into R using `. Three objects will be loaded into your R workspace:

df: data frame with three columns: text containing the original text for each message, is_spam with TRUE for spam and FALSE for non-spam messages, and words containing a character vector of words for each message. Words have been created by dividing the text at spaces at the characters .,:()?! There are some zero-length words; these occur when two of the dividing characters are adjacent.

common_words: all the words that occur more than 20 times

word_matrix: a matrix with a row for each message and a column for each common word, indicating how often the word occurs in the message.
