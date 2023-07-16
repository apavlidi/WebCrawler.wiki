## Contents

- [Methods](#methods)
- [Entities](#entities)
- [Examples](#examples)

## Methods

### Crawl

#### Crawl a URL:

    GET /crawl?url={url}

Returns an array of [UrlResponse](#urlResponse).

## Entities

### UrlResponse
| Attribute                | Description                                                                        
| ------------------------ | ---------------------------------------------------------------------------------- 
| `url`                     | Url crawled
| `links`               | A list of URLs found in the crawled Url 

## Examples

#### Crawl

Crawling a page "https://monzo.com"

    GET /crawl?url=https://monzo.com

#### Crawl with a specified limit

Crawling a page "https://monzo.com" with a limit of 10 crawled URLs.

    GET /crawl?url=https://monzo.com&limit=10