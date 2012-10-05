Partial templates separate out re-usable and repeatable blocks of code into their own files. They sit within the /templates/partials folder. Partials are similar to the idea of linking to .css or .js files in the head of an html document, but a partial can be any code used with the Stacey templating language.  

Partials do not need to be .html files. Stacey should recognize the following formats: .html, .json, .xml, .atom, .rss, .rdf & .txt

To include a partial, use the following code
``{% include 'partials/_PathToFile_' %}
_PathToFile_ can be a path to any file inside a folder structure within /templates/partials. You can have multiple partials with the same name if they are located in different folders. 

## Partial Nesting
Partials references can also be nested within other partials.