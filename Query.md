## Query

### 1970 vision of keyword 
* problem: some words are really rare and easy to query, but something like "the" doesn't work really well  
* Besides "term frequency", "importance of words" became reference as well
e.g. .edu document is more preferred than .com document 


### 1970 score function 
* using TIF DIF 
* Term frequency: keyword appears in the document 
* Document frequency: fractions of documents in the universe contains keyword
* Formula:..... I forget to write it down 
* score --> 0 for really frequent word

### prototype of Google 
* Rank the most cited document. who cited "your document" also matters 
* importance of page  ≈ sum of importance of pages linked to the page


### Ranking Factors 
* TIF DIF score
* click 
* time on page (negative sign: if user clicks one page and goes back really quick)


### Ranking and Recall //I feel confused about this part 
* recall set
* score functions happened in the recall time, ahead of query time 


### Bigrams
* indexing words together "the white house"
* prefer the result with the words appear to each other

 