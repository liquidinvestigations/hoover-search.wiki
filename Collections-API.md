This is a proposal for a new API between hoover-search and hoover-snoop, so that hoover-search does the elasticsearch indexing, by querying a simple api provided by hoover-snoop. This opens up the possibility of implementing other dynamic collections without snoop, e.g. a database containing the output of a scraper. The API is designed so that it can be implemented using static files.

### An example
When configuring a new collection in hoover-search, one must provide a name and a URL:
```shell
./manage.py addcollection foo https://example.com/foo/
```

GET on that URL returns a JSON document with metadata:
```json
{
  "name": "The collection named Foo!",
  "description": "some long text here, perhaps markdown?",
  "feed": "latest",
  "data_urls": "data/{id}.json"
}
```

`latest` (which resolves to `https://example.com/foo/latest`) returns a list of documents:
```json
{
  "documents": [
    {"id": "12742", "version": "2016-10-30T15:04:05.801Z"},
    {"id": "12741", "version": "2016-10-30T15:04:04.320Z"}
  ],
  "next": "latest?from=2016-10-30T15:03:01.983Z"
}
```

hoover-search can poll the `latest` URL, say every 10 minutes, to index new/updated documents. Of course, it should first fetch the collection top-level URL, in case the `latest` URL has changed :)

The first document, `12742` (applying the `data/{id}.json` template, it resolves to `https://example.com/foo/data/12742.json`), returns:
```json
{
  "id": "12742",
  "version": "2016-10-30T15:04:05.801Z",
  "digest": {
    "filename": "file/two.pdf",
    "tilte": "metadata extracted by tika",
    "text": "body text extracted by tika",
    "... other fields ...": "..."
  }
}
```

`id` must be the same as the requested document. `version` is an opaque string that will be compared in lexicographical order - UTC timestamps in ISO format work fine. A larger version value means the document was updated and should be reindexed. Once a reader encounters a known `(id, version)` pair, it can assume all the subsequent documents have been seen in a previous enumeration.

hoover-search will send the `digest` object to elasticsearch. The index will be `foo` (by default, the collection's slug, but it can be customized), the document type will be `hooverdoc`, and the id will be `file/two.pdf`.

### Implementation in snoop
For the current URL scheme of hoover-snoop, the metadata URL for collection `foo` can be `http://localhost:8000/foo/`:
```json
{
  "name": "The collection named Foo!",
  "description": "some long text here, perhaps markdown?",
  "feed": "latest",
  "data_urls": "{id}/json"
}
```

### Other views into the documents
We still need to serve original documents, OCRed files, and `.msg` emails as `.eml`. Perhaps they should be returned as an extra top-level list in the digest response:
```json
{
  "id": "1234",
  "modified": "2016-10-30T15:04:05.801Z",
  "digest": "...",
  "views": [
    {"slug": "raw", "name": "Raw", "url": "1234/raw/email_807321.msg"},
    {"slug": "ocr-s1", "name": "OCR source 1", "url": "1234/ocr/s1"},
    {"slug": "ocr-s2", "name": "OCR source 2", "url": "1234/ocr/s2"},
    {"slug": "eml", "name": "As .eml", "url": "1234/eml/email_807321.eml"}
  ]
}
```

### Regular expressions in data URLs
In order to support large static collections, we must allow the files to be organized into folders. Take for instance the MOFs collection (Romanian Official Gazette). A document's ID, `mof4_2016_3155`, tells us the part (`4` - registry of companies), the year (`2016`), and serial number (`3155`). It would be found at a path like `mof4/2016/mof4_2016_3155.pdf`. Therefore, we can make use of the ID structure to define the data URL, using regular expressions:

```json
{
  "name": "Romanian Official Gazette",
  "id_pattern": "^mof(?P<part>\\d)_(?P<year>\\d{4})_",
  "data_urls": "data/mof{part}/{year}/{id}.json"
}
```