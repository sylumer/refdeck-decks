---
theme: default
version: 1.0
tags: [jekyll, liquid, reference]
---

# Jekyll Liquid Tags & Filters

The Liquid templating syntax Jekyll sites use in layouts, includes, and posts — plain `{% %}` tags/`{{ }}` output, plus the Jekyll-specific tags and filters layered on top of base Liquid.

## Output vs. tags

| Syntax                     | Purpose                                          |
| :------------------------- | :----------------------------------------------- |
| `{{ variable }}`           | Output a value                                   |
| `{{ variable \| filter }}` | Output a value, transformed by a filter          |
| `{% tag %}`                | Logic/control flow, produces no direct output    |
| `{%- tag -%}`              | Same, but strips surrounding whitespace/newlines |

## Control flow

```liquid
{% if page.draft %}
  DRAFT
{% elsif page.category == "release" %}
  RELEASE
{% else %}
  POST
{% endif %}

{% unless page.hidden %}
  visible content
{% endunless %}

{% for post in site.posts limit:5 %}
  {{ post.title }}
{% endfor %}

{% case page.layout %}
  {% when "post" %} it's a post
  {% when "page" %} it's a page
  {% else %} something else
{% endcase %}
```

## Jekyll-specific tags

| Tag                                         | Purpose                                                  |
| :------------------------------------------ | :------------------------------------------------------- |
| `{% include file.html %}`                   | Insert `_includes/file.html`                             |
| `{% include file.html param="x" %}`         | Include with a param, read as `{{ include.param }}`      |
| `{% include_relative path/file.html %}`     | Include relative to the current file, not `_includes/`   |
| `{% raw %}...{% endraw %}`                  | Output Liquid syntax literally, unprocessed              |
| `{% highlight ruby %}...{% endhighlight %}` | Syntax-highlighted code block (Rouge)                    |
| `{% link _posts/2026-01-01-foo.md %}`       | Resolve a permalink to another collection item           |
| `{% post_url 2026-01-01-foo %}`             | Resolve a permalink to a post by filename (no extension) |
| `{% seo %}`                                 | Emit SEO/meta tags (from `jekyll-seo-tag` plugin)        |

## Common filters

| Filter          | Example                                                     | Effect                                  |
|:----------------|:------------------------------------------------------------|:----------------------------------------|
| `date`          | `{{ page.date \| date: "%b %-d, %Y" }}`                     | Format a date (strftime syntax)         |
| `slugify`       | `{{ "My Title" \| slugify }}`                               | `my-title`                              |
| `where`         | `{{ site.posts \| where: "category", "x" }}`                | Filter a collection                     |
| `where_exp`     | `{{ site.posts \| where_exp: "p", "p.tags contains 'x'" }}` | Filter with an expression               |
| `sort`          | `{{ site.posts \| sort: "title" }}`                         | Sort a collection                       |
| `group_by`      | `{{ site.posts \| group_by: "category" }}`                  | Group into `{name, items}` structs      |
| `jsonify`       | `{{ page.tags \| jsonify }}`                                | Serialise to JSON                       |
| `markdownify`   | `{{ page.excerpt \| markdownify }}`                         | Render Markdown to HTML                 |
| `absolute_url`  | `{{ "/foo" \| absolute_url }}`                              | Prefix with `site.url` + `site.baseurl` |
| `relative_url`  | `{{ "/foo" \| relative_url }}`                              | Prefix with `site.baseurl` only         |
| `strip_html`    | `{{ content \| strip_html }}`                               | Remove HTML tags                        |
| `truncatewords` | `{{ content \| truncatewords: 20 }}`                        | Truncate to N words                     |
| `default`       | `{{ page.author \| default: "Anonymous" }}`                 | Fallback if nil/empty                   |

## Front matter access

| Variable      | Refers to                                         |
| :------------ | :------------------------------------------------ |
| `page.*`      | Current page/post's front matter                  |
| `site.*`      | Site-wide config (`_config.yml`) and collections  |
| `layout.*`    | The current layout's own front matter             |
| `content`     | Rendered body being wrapped by the current layout |
| `include.*`   | Params passed into the current `{% include %}`    |
| `site.data.*` | YAML/JSON/CSV files under `_data/`                |

## Gotchas

- Filters chain left to right: `{{ x | upcase | truncate: 10 }}` upcases *then* truncates.
- `{% raw %}` is essential when documenting Liquid syntax itself — without it, Jekyll tries to execute the example tags.
- `include` vs `include_relative`: `include` always looks in `_includes/`; `include_relative` resolves relative to the including file's own directory — easy to reach for the wrong one.
- Liquid has no real user-defined functions — complex logic belongs in a plugin (Ruby) or a `_data` file, not an ever-deeper nest of `{% if %}`/`{% assign %}`.
