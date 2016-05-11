## Site supported Markdown
EITI uses `kramdown` for its markdown syntax

## EITI content pages

Every EITI content page contains [Jekyll Front Matter](https://jekyllrb.com/docs/frontmatter/) that contains important attributes that are pertinent to that particular page. **EITI content pages contain `layout: content` in their Front Matter.** For example, the [Federal Production Downloads page](_downloads/federal-production.mdhttps://raw.githubusercontent.com/18F/doi-extractives-data/dev/_downloads/federal-production.md) has this Front Matter:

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

In this example, the `title_display` and `breadcrumb` attributes generates a breadcrumb and title for the page, like so: 

![Example of Title and Breadcrumb](https://cloud.githubusercontent.com/assets/4803473/15197335/8b41276c-1796-11e6-9e3c-fce48de92066.png)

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

