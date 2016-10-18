## ui
* ~~Make it easy to work on UI code using the demo server as backend~~
* ~~Allow text selection in search results~~
* ~~After choosing number of results from dropdown, auto-perform new search~~
* ~~Sort results by relevance, newest, oldest~~
* ~~Cache `app.js` (use webpack-generated hash and cache forever?)~~
* ~~Loading indicator for search results and document preview~~
* Auto-load hypothesis on document preview page
* Group results by hash (maybe use elasticsearch [field collapsing](https://www.elastic.co/guide/en/elasticsearch/guide/current/top-hits.html)?)
* Filter by `date`, `filetype`, `language`
* Browse tree of files
* Visualize search results breakdown by filetype, language, collection, date histogram
* Show document's word count in search results
* In the collections sidebar menu, show number of documents for each
* Render document page from hoover-ui (it's currently rendered by hoover-snoop)
* Email threads
  * Tag all emails in a thread with the same ID
  * Create a meta-document for the whole thread, show it in the search results instead of all the emails
* Higher-order search
  * Fold quoted text in message replies when showing the whole thread
  * Batch search
  * Use list of terms from external source (e.g. gist file)
  * Venn diagram to see overlap between sets of search results
* Permalinks with document id, md5 and sha1
  * If multiple documents share the same hash, present a menu with all of them
  * All permalink versions should contain `<link rel=canonical>` pointing to the document id permalink
* Links to possible searches
  * Email address
  * Names of people and companies
  * Bank accounts, phone numbers
* Clipboard
  * Highlight entities, add them to clipboard with one click
  * Use clipboard to make batch searches
* Collection details page
  * Name, description
  * Who owns and hosts the collection (collections can be indexed from a remote server hosted by someone else)
  * How many documents; breakdown by filetype, language, document dates (a few buckets of values, for example: "2013, 2014, 2015" or "May, June, July, August 2015" or "26 to 29, July 2015"), source (e.g. if the collection contains news articles from multiple publishers)
  * How to download the whole collection or import it into your own hoover

## backend
* Scan indexed files for viruses ([ClamAV](http://www.clamav.net)?)
* Log in with privacyidea (rest api) and/or yubikey aes algorithm
* Show collections django admin page even if elasticsearch is down
* `./run` script for snoop that starts on port `8001` by default
* Detect language for all documents
* Replace `rev` with timestamp of last digest
  * Allow minor digest updates that don't change timestamp
* Parents and containers
  * New field `container_id`, links to parent archive/email or top-level folder in the collection
  * Data migration so that `parent_id` points to parent folder
  * Remove `path` field and calculate value on the fly?
* Generalize access to dataset repositories
  * Read files from HTTP server in addition to local filesystem (WebDAV?)
  * Handle multiple datasets with same snoop instance
* Refactor worker API
  * Expose a single function: digest a set of documents
  * `./manage.py digestqueue` should report how many jobs it created
  * `./manage.py retry digest` to reset `started` flag on jobs
* Metrics for kibana
  * Finished jobs (fields: queue name, data, start time, duration, success)
  * System metrics (load, cpu, swap, disk free, memory of various services) - use code from github.com/python-diamond/Diamond/tree/master/src/collectors
* Descriptive search errors in UI (e.g. elasticsearch is down, query syntax error)
* Extract file upload code to `hoover.contrib.uploads`
* Package for PyPI
  * `pip install Hoover-Snoop[twofactor]`
  * `SNOOP_SETTINGS=settings.py snoop serve -t 2` (run with waitress, 2 threads)
* Collection access
  * Map groups instead of users
  * Access types: *anybody*, *all logged-in users*, *users in a group*
* Set `filetype` for image and video files
* Detect email threads and tag all emails with a *thread-id* value (https://cr.yp.to/immhf/thread.html)
* Import CSV file, one document per row
* Detect entities (names, IBANs, emails, phone numbers, websites, etc); normalize and index them separately or use custom tokenizer

## demo datasets
* Restore 5secunde integration
* Romanian gazette (MOFs)
* Luxembourg gazette
* US Embassy Cables
* [Enron dataset](https://www.cs.cmu.edu/~./enron/)
* OpenCorporates
* EU tenders from TED
* Offshore Leaks

## meta
* Narrative overview docs
* Travis
* Auto deploy demo server when github master is updated
* [[Installation package|Package]] modelled after homebrew
* [[Embedding solution|Embed]] to help with publishing
