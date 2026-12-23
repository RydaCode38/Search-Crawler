# Search Crawler

**Search-result and page-text extraction prototype**

An interactive Python utility for exploring indexed web results and extracting a limited amount of readable content from public pages.

[Deutsch](README.de.md) · [Source script](Search%20crawler.py) · [Other projects](https://github.com/RydaCode38)

**Status:** Legacy prototype · Python · Local execution

## Features

- Search results with title, URL and snippet.
- Optional extraction from a bounded subset of result pages.
- HTML cleanup and shortened readable text using Beautiful Soup.
- Configurable result limits, timeouts and request pauses.

## Workflow

```text
User query → Search index → Results → Optional page parsing → Terminal
```

## Getting started

You need Python 3 and internet access for the external services. The dependencies are based on the original imports; current package-version compatibility has not been verified.

```bash
git clone https://github.com/RydaCode38/Search-Crawler.git
cd Search-Crawler
python -m venv .venv
```

Activate the environment (`.venv\\Scripts\\activate` on Windows, `source .venv/bin/activate` on macOS/Linux), then:

```bash
python -m pip install -r requirements.txt
python "Search crawler.py"
```

Run the interactive prompt with a public topic and use exit to quit. The script can request up to five result pages by default; only crawl sites that permit it.

## Limitations and development status

Results depend on external search services. The crawler is not a full-text search index and does not execute JavaScript. Respect robots.txt, site terms, rate limits and data protection; the prototype itself does not enforce robots.txt. Live results were not retested.

The original implementation has been retained. This documentation describes the existing source; it is not a new tested release or a claim of production readiness.

## Maintainer

[RydaCode38](https://github.com/RydaCode38)
