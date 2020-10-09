## Abstract:
Definition of the format for pagination, sorting and filtering returned by REST APIs in the context of Waterdog projects.

## Introduction/motivation:
Data grids are a common requirement for various APIs. We should adopt a "standard" format that covers the most common use cases (pagination, sorting, filtering, etc) that plays well with the front-end libraries we usually tend to use.

### Requirements:
- For pagination requests we should be able to limit size and the current page of the results. The response should indicate the total of available elements so that front-end libraries can present the pagination controls.
- For sorting requests we should be able to select one or more fields to order the results and indicate if in ascending or descending order.
- For filter requests we should be able to select one or more fields and indicate the value we want to use as a filter.

### References:
- https://jsonapi.org/format/#fetching-pagination
- https://jsonapi.org/format/#fetching-sorting
- https://jsonapi.org/recommendations/#filtering

## Proposed query filter format:

__page[number]=0&page[size]=10__: URL query filters to select current page number and size of results.

__sort[id]=desc&sort[brand]=asc__: URL query filter to select the order of the results and its order, e.g. in this example the results are first ordered in descending order by id and then in ascending order by brand. 

__filter[brand]=brand1,brand2&filter[model]=model1__: URL query filter to filter fields by the provided values.

### Examples:

__a) Pagination:__

```javascript
/resource?page[number]=0&page[size]=2
[
 {
     "id": 1,
     "brand": "brand1",
     "model": "model1"
     
 },
 {
     "id": 2,
     "brand": "brand2",
     "model": "model2"
 }
]

HEADERS:
vnd.ktortemplate.pagination.first: true
vnd.ktortemplate.pagination.last: false
vnd.ktortemplate.pagination.links.first: /resource?page[number]=0&page[size]=2
vnd.ktortemplate.pagination.links.last: /resource?page[number]=1&page[size]=2
vnd.ktortemplate.pagination.links.next: /resource?page[number]=1&page[size]=2
vnd.ktortemplate.pagination.links.prev: /resource?page[number]=0&page[size]=2
vnd.ktortemplate.pagination.links.self: /resource?page[number]=0&page[size]=2
vnd.ktortemplate.pagination.page: 0
vnd.ktortemplate.pagination.size: 2
vnd.ktortemplate.pagination.total_elements: 3
vnd.ktortemplate.pagination.total_pages: 2
```

__b) Sorting:__

```javascript
/resource?sort[id]=desc
[
{
     "id": 2,
     "brand": "brand2",
     "model": "model2"
 },
 {
     "id": 1,
     "brand": "brand1",
     "model": "model1"
 }
]
```

__c) Filtering:__

```javascript
/resource?filter[id]=1
[
 {
     "id": 1,
     "brand": "brand1",
     "model": "model1"
 }
]
```
