## Contents

- [Assumptions](#assumptions)
- [Methods](#methods)
- [Entities](#entities)
- [Examples](#examples)

## Assumptions

Since there is no communication with the business I've made some assumptions which might be worth documenting.
I've added a limit to the web-crawl application to support more flexibility to the end-users and limit the number of URLs crawled. There might be a case where crawling a URL might take a lot of time and resources so it might also be a good way to protect our service.
The default limit is `100` if not specified.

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