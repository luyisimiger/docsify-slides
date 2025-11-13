# docsify-slides-multiple-layout
> This is a fork of [docsify-slides](https://github.com/shawntabrizi/docsify-slides)

A plugin for [`docsify`](https://docsify.js.org/) that allows you to write documentation which acts like a slideshow.

## Install

Simply include the plugin with your `docsify` project:

```html
<script src="//unpkg.com/docsify-slides-multiple-layout/dist/docsify-slides.min.js"></script>
```

## What is it?

This is a simple plugin which gives you a flexible two-column multiple layout via a custom markdown syntax.

Just add several:

```html
paragraph

<!-- slide:start -->
    left content
<!-- slide:break -->
    right content
<!-- slide:end -->

paragraph
```

or

```html
paragraph

<!-- slide:start -->
    left content
<!-- slide:break-# -->
    right content
<!-- slide:end -->

paragraph
```

where `#` is the percent of the total width you want the left side of the slide to be. (i.e. `<!-- slide:break-60 -->`)

Check out the [example](https://luyisimiger.github.io/docsify-slides).

### Features

1. Responsive multiple two column layout for your markdown pages.
2. [Other features](https://shawntabrizi.github.io/docsify-slides/#/?id=features)
