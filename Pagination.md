## Pagination filters

By default, only ten resources are returned for _plural_ queries (e.g. `/objects`, `/layers`). Use the pagination parameters described below to request more (or less) resources per page.

The API uses the [`Link` header](https://developer.github.com/v3/#link-header) to set pagination information.

### `per_page`

- Name: `per_page`
- Resources: all
- Parameters:

Name       | Type       | Description
:----------|:-----------|:-------------------------------------------------------
`per_page` | integer    | Amount of resources per returned page

- Example: `/objects?per_page=100`

### `page`

- Name: `page`
- Resources: all
- Parameters:

Name       | Type       | Description
:----------|:-----------|:-------------------------------------------------------
`page`     | integer    | Page number of returned page

- Example: `/objects?page=100`
