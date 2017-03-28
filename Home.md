Welcome to the rdf_biodiversity wiki!

# Purpose

Leverage on Linked Open Data ( alias Semantic Web ) technologies from W3C ( RDF, OWL, SPARQL, LDP ) to develop web and smartphone applications for recording and accessing nature observations.
For a start, we will focus on botanical observations, and completely open data (Creative Commons licence or similar).

# Rationale
The Linked Open Data movement, that started some 15 years ago, offers a rich echosystem of interoperable data and data models.
Through data formats (Turtle, RDF/XML, JSON-LD) and Web API's (SPARQL, LDP) it facilites data sharing more than any other techniques (pure XML & JSON, classic REST API's) . The SPARQL databases are extremely flexible, and perfectly stadardized, compared to SQL and document or graph databases.

# Building bricks

We will leverage on:
- ontology: Darwin-SW : the Github project : https://github.com/darwin-sw/dsw ; *article* : Darwin-SW: Darwin Core-based terms for expressing biodiversity data as RDF, at URI http://www.semantic-web-journal.net/content/darwin-sw-darwin-core-based-terms-expressing-biodiversity-data-rdf-1 ; web page : [Darwin Core RDF Guide](http://rs.tdwg.org/dwc/terms/guides/rdf/)
- server SPARQL framework : https://github.com/jmvanel/semantic_forms
- data: we need species list for a given territory
  - for France, the Tela Botanica data in CSV are here: Base de données des Trachéophytes de France métropolitaine (bdtfx), at URI http://referentiels.tela-botanica.org/referentiel/index.php?module=Informations&ref=bdtfx
    We will translate this in RDF with `semantic_forms` using the Darwin-SW ontology.

# Prototype application with `semantic_forms`

It is easy to load an ontology into semantic_forms, and obtain a form for a given class, as explained in the user Manual https://github.com/jmvanel/semantic_forms/wiki/User_manual#creating-a-new-resource-of-some-rdf-type .

Here is the result:
http://semantic-forms.cc:9111/create?uri=http%3A%2F%2Frs.tdwg.org%2Fdwc%2Fterms%2FIdentification&uri=http%3A%2F%2Fraw.githubusercontent.com%2Fjmvanel%2Fsemantic_forms%2Fmaster%2Fvocabulary%2Fforms%23personForm

Then the next steps are:
- add (french) translations of the Darwin-SW ontology: DONE here: https://github.com/jmvanel/rdf-i18n/tree/master/dsw
- load species list for France from bdtfx (or we can link to dbPedia URI's for Taxons)
- in `semantic_forms` , configure completion for internal /lookup service instead of dbPedia
- in `semantic_forms` , build forms for indirect links (for entering geographical coordinates of observation)

