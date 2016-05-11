## Site supported Markdown
EITI uses `kramdown` for its markdown syntax

## Jekyll Front Matter
EITI is powered by the static generator, [Jekyll](https://jekyllrb.com/). At the heart of Jekyll is the ability to assign ['Front Matter'](https://jekyllrb.com/docs/frontmatter/) to an HTML page to specify routing information, or provide information that informs the unique layout of that page. Jekyll Front Matter is easy to spot. It appears at the top of the page in files with the `.md` or `.html` file extensions, and looks like this: 

```
---
title: Some title
permalink: /some-route/
layout: content
---
```

## EITI content pages
An EITI 'content' page is a **page that has the layout set to content**, such as in the example above.

For example, the [Federal Production Downloads page](_downloads/federal-production.mdhttps://raw.githubusercontent.com/18F/doi-extractives-data/dev/_downloads/federal-production.md) has this Front Matter:

```
---
title: Federal Production | Documentation
title_display: Federal Production by Location
layout: content
permalink: /downloads/federal-production/
breadcrumb:
  - title: Downloads
    permalink: /downloads/
---
```

In this example, because the Front Matter contains `layout: content`, Jekyll knows to generate a breadcrumb using the `title_display` and `breadcrumb` attributes, and we end up with something like this:

![Example of Title and Breadcrumb](https://cloud.githubusercontent.com/assets/4803473/15197335/8b41276c-1796-11e6-9e3c-fce48de92066.png)

### Available attributes
* **layout**: should be set to 'content' for all EITI content pages.
* **title**: text that displays in the site `<head>`. It is visible in your browser tab or when a page appears as an embedded link.
* **title_display** (optional): The page title visible on the top of the content. If there is no `title_display` specified, it will default to using `title`.
* **breadcrumb** (optional): The breadcrumb is an indicator of which section of the site a particular page is in. It has two attributes, `title`, for display text and `permalink`, for the associated link.
* **permalink**: the relative file path to that page. For example, if you were creating a page that could be found at `https://example.com/page/one/`, the permalink would be `/page/one/`. Make sure to end and begin with a `/` to avoid routing issues.
* **resource** (optional): This attribute is used in the Case Studies pages to create an associated resource icon. 
  * Only include for Case Studies pages
  * On Case Studies pages that are resource agnostic, specify `default`. 
* **selector** (optional): Selector 
* ** nav_items** (optional): Nav items

### Emphasize a paragraph

In both Github-Flavored Markdown or kramdown, using blockquote syntax (`>`) generates a blockquote, so that this

```
> Example blockquote
>
> that has two lines
```

becomes this:

> Example blockquote
>
> that has two lines

In EITI content pages, or EITI pages that



```
___
title: Campbell County, Wyoming | Case Studies
title_display: Campbell County, Wyoming
layout: content
permalink: /case-studies/campbell/
resource: coal
nav_items:
  - name: intro
    title: Top
  - name: geology
    title: Geology and history
  - name: production
    title: Production
  - name: employment
    title: Employment
  - name: revenue
    title: Revenue
  - name: costs
    title: Costs
  - name: data
    title: Data
selector: list
___
```