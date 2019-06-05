Following these [instructions](http://docs.openlinksw.com/virtuoso/rdfsparqlrulefulltext/) indexes were built on:
* name: DB.DBA.RDF_OBJ_FT_RULE_ADD(null, 'http://schema.org/name', 'schemaName');
* title: DB.DBA.RDF_OBJ_FT_RULE_ADD(null, 'http://schema.org/title', 'schemaTitle');
* description: DB.DBA.RDF_OBJ_FT_RULE_ADD(null, 'http://schema.org/description', 'schemaDescription');
* keywords: DB.DBA.RDF_OBJ_FT_RULE_ADD(null, 'http://schema.org/keywords', 'schemaKeywords');
* identifier: DB.DBA.RDF_OBJ_FT_RULE_ADD(null, 'http://schema.org/identifier', 'schemaIdentifier');


Doesn't seem to work that well, so returning to *FILTER regex* as main query. If that fails I use *bif:contains*