# Fun Runs 2K15 Technical Wiki

## Sorting

Sorting the data proved interesting, since we store our prices, distances, rainfall, altitude, and many other fields not as integers or numbers, but as strings. To enable sorting, we used regular expressions to convert the strings to numbers and then sort by those.

## Searching

Initially we were going to use Apache Solr to handle all of our text searching, but after struggling to import our database into Solr, we fell back to using the built-in search in PostGreSQL