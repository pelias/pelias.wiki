
## POIs
 - 

## Addresses
 - Abbreviated words causing jumpiness
   - Ex: `text=130 dean street` Matches for st and street, but not anything in between
 - valid results without zipcodes are ranked lower than very bad results with matching zipcode
   - often the incorrect result is in a different country, but matches the expected zipcode!
 - admin areas dominating results once typed
   - example: [http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=3577%20Jackson%20St](3577 Jackson St) matches but 
[http://pelias.github.io/compare/#/v1/autocomplete%3Ftext=3577%20Jackson%20St%20San%20Francisco,%20CA%2094118](3577 Jackson St San Francisco 94118) does not

## Admin Areas