1. *additionalProperty* is ignored because it is difficult to interpret what the properties relate to. Also, it is not a very *schema* way of modelling data.

2. *nofollow* is used by uniprot:
```
<a href="/uniprot/?query=author:%22Chen+X.%22&amp;sort=score" rel="nofollow">Chen X.</a>
```
this produces:
```
http://purl.uniprot.org/citations/16243425  http://schema.org/nofollow https://www.uniprot.org/uniprot/?query=author:%22Chen+S.%22&sort=score
```
There is no [http://schema.org/nofollow](http://schema.org/nofollow). So ignoring these.

