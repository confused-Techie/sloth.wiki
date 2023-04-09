This is a collection of the Markdown Extensions we currently use on the frontend. As well as some info like links to their docs, and whether or not the new framework has support for them.

## Custom Containers

[VuePress Docs](https://v1.vuepress.vuejs.org/guide/markdown.html#custom-containers)

* [X] New Framework Support

```markdown
::: tip
This is a tip
:::
```

## Custom Container `details` block

[VuePress Docs](https://v1.vuepress.vuejs.org/guide/markdown.html#custom-containers)

This is technically using the `summary` and `details` tags

* [X] New Framework Support

```markdown
::: details
This is a details block, which does not work in IE/Edge
:::
```

## Code Tabs

[VuePress Theme Hope Docs](https://vuepress-theme-hope.github.io/v2/guide/markdown/code-tabs.html)

* [X] New Framework Support

We could use [`markdown-it-codetabs`](https://www.npmjs.com/package/markdown-it-codetabs) for this.

```markdown
@tab
```

## Includes

[VuePress Theme Hope Docs](https://vuepress-theme-hope.github.io/v2/guide/markdown/include.html)

* [X] New Framework Support

```markdown
<!-- @include: filename -->
```

Old (current, pre-vpth 2.0.0) syntax is:

```markdown
@include(filename)
```

## Footnotes

[VuePress Theme Hope Docs](https://theme-hope.vuejs.press/guide/markdown/footnote.html)

* [X] New Framework Support

Usage is the same between VuePress and new framework. Only difference being the new framework supports inline notes.

```markdown
[^Anchor text]

[^Anchor text]:link
```