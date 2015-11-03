## Reference

* [Ox](https://github.com/ohler55/ox) is a simple, fast XML parser, but it implements [its own expressions](http://www.rubydoc.info/gems/ox/Ox%2FElement%3Alocate) not XPath.

### MQL

* [Overview](https://developers.google.com/freebase/v1/mql-overview)
* [Reference](https://developers.google.com/freebase/mql/) ([alternate](http://mql.freebaseapps.com/index.html))
  * [3. The Metaweb Query Language](https://developers.google.com/freebase/mql/ch03) (skip 3.1)
  * [3.5. Directives](https://developers.google.com/freebase/mql/ch03.html#directives) ([alternate](http://wiki.freebase.com/wiki/MQL_directives))
  * [3.6. Operators](https://developers.google.com/freebase/mql/ch03.html#operators) ([alternate](http://wiki.freebase.com/wiki/MQL_operators)) ([cookbook](https://developers.google.com/freebase/v1/mql-cookbook#--constrain-numeric-and-date-properties-))
* [Read API](https://developers.google.com/freebase/v1/mqlread)

## APIs

### LittleSis

The endpoints are listed in the same order as in the [API documentation](http://api.littlesis.org/documentation). The endpoints that accept a query without an identifier are bolded.

#### [Entities](http://api.littlesis.org/documentation#entities)
* `/entity/ID`
* `/entity/ID/details`
* `/batch/entities`
* `/entity/ID/aliases`
* `/entity/ID/relationships`
* `/entity/ID/related`
* `/entity/ID/leadership`
* `/entity/ID/orgs`
* `/entity/ID/related/degree2`
* `/entity/ID/lists`
* `/entity/ID/child-orgs`
* `/entity/ID/images`
* **`/entities`** ✔
* `/entities/SCHEME/ID`
* `/entities/chains/ID;ID`

#### [Relationships](http://api.littlesis.org/documentation#relationships)

* `/relationship/ID`
* `/relationship/ID/details`
* `/batch/relationships`
* `/relationships/ID;ID`

#### [Lists](http://api.littlesis.org/documentation#lists)

* `/list/ID`
* `/list/ID/entities`
* **`/lists`** ✔

#### [References](http://api.littlesis.org/documentation#references)

* `/entity/ID/references`
* `/relationship/ID/references`
* `/entity/ID/relationships/references`
