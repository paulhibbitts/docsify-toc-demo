# Docsify Table of Contents

This is a standard Docsify 5 site with one addition: a table of contents for its pages, from the [docsify-toc](https://github.com/paulhibbitts/docsify-toc) plugin. The sidebar is for the site, and the table of contents is for the page.

## What to try

- **Scroll this page.** The section you are reading is highlighted in the table of contents.
- **Choose a heading** in the table of contents to go straight to it.
- **Make the window narrower,** or visit on a phone. The table of contents becomes an "On this page" menu above the text.
- **Open [a longer page](longer-page.md)** to see the highlight move through many headings.
- **Open [a short page](short-page.md)** to see a page with too few headings for a table of contents.

## Add it to your site

### Copy the files

Download `toc.css` and `toc.js` from the [dist folder](https://github.com/paulhibbitts/docsify-toc/tree/master/dist), and put them in your site's `assets/vendor/docsify-toc/` folder.

### Load the styles

Add this line to your `index.html` file, after your theme:

```html
<link rel="stylesheet" href="assets/vendor/docsify-toc/toc.css">
```

### Add the settings

Include `toc` in your Docsify settings:

```js
window.$docsify = {
  toc: {
    headings: 'h2, h3',
    title: 'On this page',
  },
};
```

### Load the plugin

Add this line after your settings and Docsify itself:

```html
<script src="assets/vendor/docsify-toc/toc.js"></script>
```

## Settings

| Setting | What it does | Default |
| --- | --- | --- |
| `headings` | Heading levels to list | `h1, h2` |
| `title` | Text above the table of contents | None |
| `scope` | Part of the page to look in | `.markdown-section` |

## Change the widths

Set these in your site's CSS:

```css
:root {
  --toc-width: 360px;
  --content-max-width: 720px;
}
```

The table of contents is 440px wide by default, and at least 340px. Text keeps to your theme's own maximum width unless you change it.
