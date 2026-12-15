# character-pages


## API

 https://rickandmortyapi.com/api/character?page=1

## How paging works
What does ?page= in the URL do?

It says which place to send;

What does your page variable do when someone clicks Next?

I will add one page.

How does your code know there are 42 pages, and how do your buttons stop at the ends?

Because of math.ceil. 
let totalPages = Math.ceil(data.info.count / 20); We disable it when page reaches certain number. 

## Live site

 https://babysodacodex.github.io/character-pages/







