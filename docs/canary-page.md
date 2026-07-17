---
relatedlinks: "[Related&#32link](https://example.com)"
hide-toc: true
---

# Test page for default extensions

This page contains basic example structures from every MyST and rST extension that is included in the Sphinx Stack by default.

## `canonical_sphinx`

These are the default extensions bundled into `canonical_sphinx`.

### Furo theme

This is tested by setting Furo's `hide-toc` feature to `true` in this page's metadata.

**Expectation**: The right side of the page should **not** contain a table of contents.

**Expectation**: The HTML of this page does **not** contain the following `<div>` classes:

* `toc-title-container`
* `toc-tree-container`

### MyST parser

This is tested with the `{sub-ref}` MyST directive to count words through `wordcount-words`.

**Expectation**: There is a number in the sentence "This page has {sub-ref}`wordcount-words` words".

### linkify-it-py

This is tested by writing a URL and checking that it turns into a link.

**Expectation**: //localhost is a clickable link.

**Expectation**: The HTML of this page contains

```html
<a class="reference external" href="//localhost">//localhost</a>
```

## `notfound.extension`

This is tested by accessing a non-existent sub-page of this docset.

**Expectation**: https://documentation.ubuntu.com/sphinx-stack/a renders a "Page not found" message with the same CSS styling as the rest of the documentation, maintaining the left-side navigation and upper menu.

## `sphinx_design`

This is tested by rendering sample structures based on [`sphinx-design` documentation examples](https://sphinx-design.readthedocs.io/en/latest/index.html).

### Grids

The following grid has an outer outline and three grid items:

````{grid}
:outline:

```{grid-item}
MyST grid item 1
```
```{grid-item}
MyST grid item 2
```
```{grid-item}
MyST grid item 3
```
````

```{eval-rst}
.. grid::
    :outline:

    .. grid-item::
        reST grid item 1

    .. grid-item::
        reST grid item 2

    .. grid-item::
        reST grid item 3
```

The following grid is composed of cards:

````{grid}
```{grid-item-card}  Title 1
MyST grid item card 1
```
```{grid-item-card}  Title 2
MyST grid item card 2
```
```{grid-item-card}  Title 3
MyST grid item card 3
```
````

```{eval-rst}
.. grid::

    .. grid-item-card::  Title 1

        reST grid item card 1

    .. grid-item-card::  Title 2

        reST grid item card 2

    .. grid-item-card::  Title 3

        reST grid item card 3
```

### Cards

```{card} MyST card title
Card content
```

```{eval-rst}
.. card:: reST card title

    Card content
```

The following card had header and footer text:

```{card} MyST card title
Header
^^^
Card content
+++
Footer
```

```{eval-rst}
.. card:: reST card title

    Header
    ^^^
    Card content
    +++
    Footer
```

```{card} Click me
:link: https://documentation.ubuntu.com/sphinx-stack/latest/

This MyST card links to `https://documentation.ubuntu.com/sphinx-stack/latest/`
```

```{eval-rst}
.. card:: Click me
    :link: https://documentation.ubuntu.com/sphinx-stack/latest/

    This reST card links to ``https://documentation.ubuntu.com/sphinx-stack/latest/``
```

### Dropdowns

The following dropdown is set to open by default.

```{dropdown} MyST dropdown title
:open:

Dropdown content
```

```{eval-rst}
.. dropdown:: reST dropdown title
    :open:

    Dropdown content
```

The following dropdown is closed by default, has a grey title card, and a wrench icon.

```{dropdown} MyST dropdown title
:icon: tools
:color: secondary

Dropdown content
```

```{eval-rst}
.. dropdown:: reST dropdown title
    :icon: tools
    :color: secondary

    Dropdown content
```

### Tabs

The following MyST tab sets synchronize with each other:

````{tab-set}
```{tab-item} MyST label 1
:sync: myst-label-1

MyST tab content 1
```
```{tab-item} MyST label 2
:sync:  myst-label-2

MyST tab content 2
```
````

`````{tab-set}
````{tab-item} MyST label 1
:sync:  myst-label-1

This MyST tab includes a code block:
```{code-block} python
print("hello")
```
````
````{tab-item} MyST label 2
:sync:  myst-label-2

```{card}
This MyST card is inside a MyST tab.
```
````
`````

```{eval-rst}
The following reST tab sets synchronize with each other:

.. tab-set::

    .. tab-item:: reST label 1
        :sync: rest-label-1

        reST tab content 1

    .. tab-item:: reST label 2
        :sync: rest-label-2

        reST tab content 2

.. tab-set::

    .. tab-item:: reST label 1
        :sync: rest-label-1

        This reST tab includes a code block:

        .. code-block:: python

            print("hello")

    .. tab-item:: reST label 2
        :sync: rest-label-2

        .. card::
            This reST card is inside a reST tab.
```

### Badges, Buttons and Icons

Plain inline MyST badges: {bdg-info}`info`, {bdg-info-line}`info-line`
```{eval-rst}
Plain inline reST badges: :bdg-info:`info`, :bdg-info-line:`info-line`
```

---

Clickable inline MyST badges: {bdg-link-info}`https://example.com`, {bdg-link-info-line}`https://example.com`
```{eval-rst}
Clickable inline reST badges: :bdg-link-info:`https://example.com`, :bdg-link-info-line:`https://example.com`
```

---

Clickable MyST button:

```{button-link} https://example.com
:color: info
```
```{eval-rst}
Clickable reST button:

.. button-link:: https://example.com
    :color: info
```

---

Inline MyST octicons: {octicon}`arrow-right`, {octicon}`check-circle`, {octicon}`gear`, {octicon}`x-circle`
```{eval-rst}
Inline reST octicons: :octicon:`arrow-right`, :octicon:`check-circle`, :octicon:`gear`, :octicon:`x-circle`
```

### Additional

MyST article info directive to display a block of information about an article:

```{article-info}
:avatar-link: https://executablebooks.org/
:avatar-outline: muted
:author: Executable Books
:date: Jul 24, 2021
:read-time: 5 min read
:class-container: sd-p-2 sd-outline-muted
```

reST article info directive to display a block of information about an article:

```{eval-rst}

.. article-info::
    :avatar-link: https://executablebooks.org/
    :avatar-outline: muted
    :author: Executable Books
    :date: Jul 24, 2021
    :read-time: 5 min read
    :class-container: sd-p-2 sd-outline-muted
```

## `sphinx_rerediraffe`

**Expectation**: https://documentation.ubuntu.com/sphinx-stack/test-rerediraffe redirects to `/canary-page`.

## `sphinx_reredirects`

**Expectation**: https://documentation.ubuntu.com/sphinx-stack/test-reredirects redirects to `/canary-page`.

## `sphinx_tabs.tabs`

The following MyST tab sets synchronize with each other:

````{tabs}
```{group-tab} MyST label 1
MyST tab content 1
```
```{group-tab} MyST label 2
MyST tab content 2
```
````

`````{tabs}
````{group-tab} MyST label 1

This MyST tab includes a code block:
```{code-block} python
print("hello")
```
````
````{group-tab} MyST label 2

```{card}
This MyST card is inside a MyST tab.
```
````
`````

```{eval-rst}
The following reST tab sets synchronize with each other:

.. tabs::
    .. group-tab:: reST label 1

        reST tab content 1

    .. group-tab:: reST label 2

        reST tab content 2

.. tabs::
    .. group-tab:: reST label 1

        This reST tab includes a code block:

        .. code-block:: python

            print("hello")

    .. group-tab:: reST label 2

        .. card::

            This reST card is inside a reST tab.
```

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

Example config option structure in MyST:

```{config:option} cache.enabled.myst
:shortdesc: Enable or disable caching
:type: boolean
:default: false
:scope: server
:liveupdate: true
:condition: Only available with premium license

Controls whether the application uses caching to improve performance.
```

Config options can also be cross-referenced: {config:option}`cache.enabled.myst`.

Example config option structure in reST:

```{eval-rst}
.. config:option:: cache.enabled.rest
    :shortdesc: Enable or disable caching
    :type: boolean
    :default: false
    :scope: server
    :liveupdate: true
    :condition: Only available with premium license

    Controls whether the application uses caching to improve performance.

Config options can also be cross-referenced: :config:option:`cache.enabled.rest`.
```

## `sphinx_contributor_listing`

**Expectation**: Contributor list should be displayed in the footer of the page.

**Expectation**: The HTML of this page should contain

```html
<a class="display-contributors">
```

## `sphinx_filtered_toctree`

This is tested by creating the page {ref}`hidden-page` as a sibling of this current page, and hiding it from the TOC with `:exclude:`.

**Expectation**: The left-side TOC should **not** visibly contain a page called {ref}`hidden-page`.

**Expectation**: The HTML of this page should **not** contain

```html
<a class="reference internal" href="canary-page/">Canary page</a>
```

## `sphinx_llm.txt`

This is tested by appending `llms-full.txt` to the site root.

**Expectation**: https://canonical-sphinx-stack-testing.readthedocs-hosted.com/agentic-tests/llms-full.txt contains the documentation in raw markdown text.

## `sphinx_related_links`

This is tested by adding `relatedlinks` to this page's metadata.

**Expectation**: "Related links" can be seen on the right side of this page.

## `sphinx_roles`

**Expectation**: This is a {literalref}`literal reference in MyST <https://example.com>`.

```{eval-rst}
**Expectation**: This is a :literalref:`literal reference in reST <https://example.com>`.
```

**Expectation**: The words "{spellexception}`Lorem ipsum`" should be excluded from the spell checker (MyST directive).

```{eval-rst}
**Expectation**: The words ":spellexception:`Lorem ipsum`" should be excluded from the spell checker (reST directive).
```

**Expectation**: The line of text below, starting with "If you can see this text...", should **not** be visible (MyST directive):
{none}`If you can see this text, you might have an issue with the sphinx_roles extension.`

```{eval-rst}
**Expectation**: The line of text below, starting with "If you can see this text...", should **not** be visible (reST directive):
:none:`If you can see this text, you might have an issue with the sphinx_roles extension.`
```

## `sphinx_terminal`

`user@pc` runs the command `echo 'hello'` in `~/path`. The output is `hello`.

The input command `echo 'hello'` can be copied with the copy button on the top right of the terminal:

```{terminal}
:copy:
:user: user
:host: pc
:dir: ~/path

echo 'hello MyST'

hello MyST
```

<br>

```{eval-rst}
.. terminal::
    :copy:
    :user: user
    :host: pc
    :dir: ~/path

    echo 'hello reST'

    hello reST
```

The terminal below shows only the output:

```{terminal}
:output-only:

hello MyST
```

<br>

```{eval-rst}
.. terminal::
    :output-only:

    hello reST
```

## `sphinx_ubuntu_images`

Below is an auto-generated list of all Ubuntu images for Resolute Raccoon.

MyST directive output:

```{ubuntu-images}
:releases: resolute-
```

reST directive output:

```{eval-rst}
.. ubuntu-images::
    :releases: resolute-
```

## `sphinx_youtube_links`

```{youtube} https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

There should be a "Watch on YouTube" button with an orange play icon to the right of this paragraph. This first one is generated with MyST.

All text in this section is written below the <code>```{youtube}</code> MyST directive, and should therefore render to the left of the button, wrapping around it.

After the button, the rest of the text will go back to taking up the full horizontal length of the section.

```{eval-rst}
.. youtube:: https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

There should be another "Watch on YouTube" button with an orange play icon to the right of this paragraph. This second one was generated with reST.

All text in this section is written below the `.. youtube::` reST directive, and should therefore render to the left of the button, wrapping around it.

After the button, the rest of the text will go back to taking up the full horizontal length of the section.

## `sphinx_last_updated_by_git`

Check footer of the page for text that says "Last updated on", followed by a date.

## `sphinx.ext.intersphinx`

Below are two identical references to the intersphinx guide in the official Sphinx Stack docs:

MyST reference: {ref}`sphinx-stack-docs:how-to-link-docs-intersphinx`

```{eval-rst}
reST reference :ref:`sphinx-stack-docs:how-to-link-docs-intersphinx`
```

Both should link to [documentation.ubuntu.com/sphinx-stack/latest/how-to/optional-customisation/external-referencing-intersphinx/](https://documentation.ubuntu.com/sphinx-stack/latest/how-to/optional-customisation/external-referencing-intersphinx/).

## `sphinx_sitemap`

**Expectation**: https://canonical-sphinx-stack-testing.readthedocs-hosted.com/agentic-tests/sitemap.xml contains an XML file listing all pages in this documentation set.