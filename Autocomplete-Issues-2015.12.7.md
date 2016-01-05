
## POIs
 - 

## Addresses
 - Abbreviated words causing jumpiness
   - Ex: `text=130 dean street` Matches for st and street, but not anything in between
 - valid results without zipcodes are ranked lower than very bad results with matching zipcode
   - often the incorrect result is in a different country, but matches the expected zipcode!
 - admin areas dominating results once typed
   - example: [3577 Jackson St](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=3577%20Jackson%20St) matches but 
[3577 Jackson St San Francisco 94118](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=3577%20Jackson%20St%20San%20Francisco,%20CA%2094118) does not

## Admin Areas
 - exact matches dominate more popular places
   - example: london, uk. matches Lo Lillo, Lons, Lond, Londo, and then finally London
 - lack of state abbreviations means we often find cities without the state, but not with
   - example: [Portland](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=portland) vs [Portland, OR](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=portland,%20OR)
   - this also affects address search
 - admin areas matching street text
   - this is because we don't do any address parsing to match parts of the input text
   -ex [2001 East Willard Street, Philadelphia, PA, 19134](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=2001%20East%20Willard%20Street,%20Philadelphia,%20PA,%2019134) fails where [2001 East Willard Street](http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=2001%20East%20Willard%20Street,%20Philadelphia,%20PA,%2019134) works. hitting the [search endpoint with the full address](http://pelias.github.io/compare/#/v1/search%3Ftext=2001%20East%20Willard%20Street,%20Philadelphia,%20PA,%2019134) also works, demonstrating that lack of address parsing is the culprit