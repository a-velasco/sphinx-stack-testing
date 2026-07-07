---
relatedlinks: "[Related&#32link](https://example.com)"
---

# Test page for default extensions

This page contains basic example structures from every MyST and rST extension that is included in the Sphinx Stack by default.

## `canonical_sphinx`

These are the default extensions bundled into `canonical_sphinx`.

### Furo theme

(*N/A*)

### MyST parser

(*Use [Typography verification page](https://documentation.ubuntu.com/ulwazi/content/typography-verification/) from Ulwazi?*)

### linkify-it-py

(*N/A?*)

## `notfound.extension`

Try to access this page, but introduce a typo in the URL.

The page should render a "Page not found" message with the same CSS styling as the rest of the documentation, maintaining the left-side navigation and upper menu.

## `sphinx_design`

Sample structures are based on [`sphinx-design` documentation examples](https://sphinx-design.readthedocs.io/en/latest/index.html).

### Grids

The following grid has an outer outline and three grid items:

````{grid}
:outline:

```{grid-item}
Grid item 1
```
```{grid-item}
Grid item 2
```
```{grid-item}
Grid item 3
```
````

The following grid is composed of cards:

````{grid}
```{grid-item-card}  Title 1
Grid item card 1
```
```{grid-item-card}  Title 2
Grid item card 2
```
```{grid-item-card}  Title 3
Grid item card 3
```
````

### Cards

```{card} Card title
Card content
```

The following card had header and footer text:

```{card} Card title
Header text
^^^
Card content
+++
Footer text
```

```{card} Click me
:link: https://documentation.ubuntu.com/sphinx-stack/latest/

This card links to `https://documentation.ubuntu.com/sphinx-stack/latest/`
```

### Dropdowns

The following dropdown is set to open by default.

```{dropdown} Dropdown title
:open:

Dropdown content
```

The following dropdown is closed by default, has a grey title card, and a wrench icon.

```{dropdown} Dropdown title
:icon: tools
:color: secondary

Dropdown content
```

### Tabs

The following tab set synchronizes with the next tab set:

````{tab-set}
```{tab-item} Label 1
:sync: label1

Content 1
```
```{tab-item} Label 2
:sync: label2

Content 2
```
````

The following tab set synchronizes with the previous, and nests other elements inside:

`````{tab-set}
````{tab-item} Label 1
:sync: label1

This tab includes a code block:
```{code-block} python
print("hello")
```
````
````{tab-item} Label 2
:sync: label2

```{card}
This card is inside a tab
```
````
`````

### Badges, Buttons and Icons

Plain inline badges:
{bdg-info}`info`, {bdg-info-line}`info-line`

Clickable inline badges:
{bdg-link-info}`https://example.com`, {bdg-link-info-line}`https://example.com`

Clickable button:
```{button-link} https://example.com
:color: info
```

Inline octicons: {octicon}`arrow-right`, {octicon}`check-circle`, {octicon}`gear`, {octicon}`x-circle`

### Additional

Article info directive to display a block of information about an article:

```{article-info}
:avatar-link: https://executablebooks.org/
:avatar-outline: muted
:author: Executable Books
:date: Jul 24, 2021
:read-time: 5 min read
:class-container: sd-p-2 sd-outline-muted
```

(sphinx-rerediraffe)=
## `sphinx_rerediraffe`

Appending `/test-rerediraffe` to the base URL of these docs should redirect to `/canary-page`.

(sphinx-reredirects)=
## `sphinx_reredirects`

Appending `/test-reredirects` to the base URL of these docs should redirect to `/canary-page`.

## `sphinx_tabs.tabs`

The following tab set synchronizes with the next tab set:

````{tabs}
```{group-tab} Label 1
Content 1
```
```{group-tab} Label 2
Content 2
```
````

The following tab set synchronizes with the previous, and nests other elements inside:

`````{tabs}
````{group-tab} Label 1

This tab includes a code block:
```{code-block} python
print("hello")
```
````
````{group-tab} Label 2

```{card}
This card is inside a tab
```
````
`````

## `sphinxcontrib.jquery`

(*N/A? Maybe test this through another extension that depends on jquery?*)

## `sphinxext.opengraph`

The HTML source for this page should include the following meta tags:

```html
<meta property="og:title" content="Test page for default extensions" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://canonical-sphinx-stack-testing.readthedocs-hosted.com/canary-page/" />
<meta property="og:site_name" content="Project" />
<meta property="og:description" content="This page contains basic example structures from every MyST and rST extension that is included in the Sphinx Stack by default. canonical_sphinx: These are the default extensions bundled into canoni..." />
<meta property="og:image" content="https://assets.ubuntu.com/v1/cc828679-docs_illustration.svg" />
<meta property="og:image:alt" content="Project" />
```

## `sphinx_config_options`

Example config option structure:

```{config:option} cache.enabled
:shortdesc: Enable or disable caching
:type: boolean
:default: false
:scope: server
:liveupdate: true
:condition: Only available with premium license

Controls whether the application uses caching to improve performance.
```

Config options can also be cross-referenced: {config:option}`cache.enabled`.

## `sphinx_contributor_listing`

(*Needs troubleshooting: Configured conf.py and footer, but contributors are not displayed*)

<!-- https://github.com/canonical/sphinx-contributor-listing -->

## `sphinx_filtered_toctree`

{ref}`hidden-page` is below this page, but excluded from the toctree.

## `sphinx_llm.txt`

(*Find markdown artifacts?*)

## `sphinx_related_links`

See "Related link" on the right side of the page, below the contents.

## `sphinx_roles`

This is a {literalref}`literal reference <https://example.com>`.

The words "{spellexception}`Lorem ipsum`" should be excluded from the spell checker.

The line of text below should not be visible:
{none}`If you can see this text, you might have an issue with the sphinx_roles extension.`

## `sphinx_terminal`

`user@pc` runs the command `echo 'hello'` in `~/path`. The output is `hello`.

The input command `echo 'hello'` can be copied with the copy button on the top right of the terminal:

```{terminal}
:copy:
:user: user
:host: pc
:dir: ~/path

echo 'hello'

hello
```

The terminal below shows only the output `hello`:

```{terminal}
:output-only:

hello
```

## `sphinx_ubuntu_images`

Below is an auto-generated list of all Ubuntu images for Resolute Raccoon (26.04):

```{ubuntu-images}
:releases: resolute-
```

## `sphinx_youtube_links`

```{youtube} https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

There should be a "Watch on YouTube" button with an orange play icon to the right of this text.

All text in this section is written below the `youtube` directive, and should therefore render to the left of the button, wrapping around it.

After the button, the rest of the text will go back to taking up the full horizontal length of the section.

## `sphinxcontrib.cairosvgconverter`

(*N/A?*)

## `sphinx_last_updated_by_git`

Check footer of the page for text that says "Last updated on" and a date.

## `sphinx.ext.intersphinx`

Below is a link to the intersphinx guide in the official Sphinx Stack docs:

{ref}`sphinx-stack-docs:how-to-link-docs-intersphinx`

It should go to `https://documentation.ubuntu.com/sphinx-stack/latest/how-to/optional-customisation/external-referencing-intersphinx/`

## `sphinx_sitemap`

Appending `/sitemap.xml` to the base URL of this documentation should display an XML file listing all pages.