# IEC Electropedia in RDF

Here is a proposed representation of IEC Electropedia (https://www.electropedia.org)
as RDF, namely using the SKOS, SKOSXL, KOS ontologies.

I took one of the concepts with richest reepresentation ([impedance](https://www.electropedia.org/iev/iev.nsf/display?openform&ievref=131-12-43))
and converted it

Notes:
- I make the full concept hierarchy, eg:
  - `<>` Electropedia `ConceptScheme`
  - `<131>` Circuit theory `<area>`. Link up is `skos:topConceptOf`
  - `<131-12>` Circuit elements and their characteristics `<section>`. Link up is `skos:broader`
  - `<131-12-43>` Impedance `Concept`. Link up is `skos:broader`
- The types of nodes are represented as `xkos:level`, but I need to check this.
  An alternative is to use `dct:type`
- I capture lateral links from definitios, eg "impedance" has a link to "volage",
  which I express as `skos:related`
- Only EN, FR languages are captured.
- Other languages have only labels (not definitions) at this site; 
  but there are German definitions at https://www.dke.de/de/services/iev-woerterbuch
- Definitions are assumed to be in Markdown 
  with embedded Latex math, including `$..$` and `$$..$$`.
  If the source has MathML, I'd suggest to convert to this simpler notation
- I've added links to various resources: DKE IEV, Wikidata, Wikipedia, QUDT.
  These links need to be extracted from various correlation datasets and cannot be added systematically
- I use `skosxl` to capture labels as nodes, and then `lexinfo` to express grammatical gender
- I use `loc-lang:` (http://id.loc.gov/vocabulary/iso639-1/ , part of LoC Authorities) to capture languages

Related work:
- https://github.com/glossarist/iev-data for a Ruby gem that parses Excel exports from IEV 