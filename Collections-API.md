This is a proposal for a new API between hoover-search and hoover-snoop, so that hoover-search does the elasticsearch indexing, by querying a simple api provided by hoover-snoop. This opens up the possibility of implementing other dynamic collections without snoop, e.g. a database containing the output of a scraper. The API is designed so that it can be implemented using static files.

When configuring a new collection in hoover-search, one must provide a name and a URL:
```shell
./manage.py addcollection foo https://example.com/foo/
```

GET on that URL returns a JSON document with metadata:
```json
{
  "name": "The collection named Foo!",
  "description": "some long text here, perhaps markdown?",
  "documents": "latest",
  "digest_urls": "digest/{id}",
  "raw_urls": "raw/{digest.filename}"
}
```

`latest` (which resolves to `https://example.com/foo/latest`) returns a list of digested documents:
```json
{
  "timestamp": "2016-10-30T15:04:05.801Z",
  "documents": {
    "file/one.pdf":  "2016-10-30T15:04:05.801Z",
    "email/two.eml": "2016-10-30T15:04:02.320Z"
  },
  "next": "latest?from=2016-10-30T15:04:02.320Z"
}
```

hoover-search can poll the `latest` URL, say every 10 minutes, to index new/updated documents. Of course, it should first fetch the collection top-level URL, in case the `latest` URL has changed :)

The first document, `file/one.pdf` (applying the `digest/{id}` template, it resolves to `https://example.com/foo/digest/file/one.pdf`), returns:
```json
{
  "id": "file/one.pdf",
  "modified": "2016-10-30T15:04:05.801Z",
  "digest": {
    "filename": "file/one.pdf",
    "tilte": "metadata extracted by tika",
    "text": "body text extracted by tika",
    "... other fields ...": "..."
  }
}
```

hoover-search will send the `digest` object to elasticsearch. The index will be `foo` (by default, the collection's slug, but it can be customized), the document type will be `hooverdoc`, and the id will be `file/one.pdf`.

The raw document is obtained by replacing `digest.filename` into `raw/{digest.filename}` which yields `https://example.com/foo/raw/file/one.pdf`.

For the current URL scheme of hoover-snoop, the metadata URL for collection `foo` can be `http://localhost:8000/foo/`:
```json
{
  "name": "The collection named Foo!",
  "description": "some long text here, perhaps markdown?",
  "documents": "latest",
  "urls": {
    "digest": "doc/{id}/json",
    "raw": "doc/{id}/raw/{digest.filename}"
  }
}
```

This leaves open the question of viewing OCRed documents and downloading `.msg` emails as `.eml`. Perhaps they should be returned as an extra top-level object in the digest response:
```
{
  "id": "1234",
  "modified": "2016-10-30T15:04:05.801Z",
  "digest": "...",
  "views": {
    "OCR source 1": "doc/1234/ocr/s1",
    "OCR source 2": "doc/1234/ocr/s2",
    "Download as .eml": "doc/1234/eml/msg_807321.eml"
  }
}
```
