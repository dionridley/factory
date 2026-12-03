# Writing research pages

Research is written as plain HTML pages that share one stylesheet, `style.css`, at the top of the research folder. The frame of every page is fixed, so that every page in every research folder looks and navigates the same way. Everything inside `<main>` is yours to shape to the content.

## Rules for every page

- **No scripts, and nothing loaded from outside the folder.** No `<script>`, no fonts, no CDN links, no embedded images from other sites. The pages have to open from the file system, offline, years from now. Refer to an image by linking to it.
- **No `<style>` blocks and no `style=""` attributes.** The look comes from `style.css`, through the classes listed below. If the content needs something the stylesheet does not have, use plain HTML elements and accept the default look; do not invent classes.
- **Escape `<`, `>` and `&` in text and in code samples** (`&lt;`, `&gt;`, `&amp;`). A missed `<App />` or `<li>` does not show an error. It disappears from the page, and the reader never knows it was there.
- **Write the content, not a design.** Use a table for things compared along the same columns, cards for a few options side by side, a list for a list. Do not wrap ordinary paragraphs in boxes.

## The frame

Copy this for every page and fill it in. Paths to `style.css` and to other pages are relative, so a page inside a chapter folder uses `../style.css`.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>[Page title] · [Research title]</title>
<link rel="stylesheet" href="../style.css">
</head>
<body>

<nav class="crumbs" aria-label="Breadcrumb">
  <a href="../index.html">[Research title]</a><span>›</span><a href="index.html">[Chapter title]</a><span>›</span>[Page title]
</nav>

<header class="page">
  <p class="kicker">[Chapter 2 · Page 1 of 7]</p>
  <h1>[Page title]</h1>
  <p class="lede">[One sentence saying what this page covers.]</p>
</header>

<nav class="toc" aria-label="On this page">
  <b>On this page</b>
  <ol>
    <li><a href="#[section-id]">[Section heading]</a></li>
  </ol>
</nav>

<main>

<div class="tldr">
  <b>TL;DR</b>
  <p>[The takeaway, in two or three sentences.]</p>
</div>

<h2 id="[section-id]">[Section heading]</h2>
<p>...</p>

<h2 id="sources">Sources for this page</h2>
<ul class="sources">
  <li><a href="https://...">[Title of the source]</a> <small>[who published it]</small></li>
</ul>

</main>

<nav class="pager" aria-label="Page">
  <a rel="prev" href="[file]"><small>Previous</small>[Title]</a>
  <a rel="up" href="index.html"><small>Up</small>[Chapter or research title]</a>
  <a rel="next" href="[file]"><small>Next</small>[Title]</a>
</nav>

<p class="foot">Researched [YYYY-MM-DD].</p>

</body>
</html>
```

Keep the parts in this order: `crumbs`, `header.page`, `toc`, `main`, `pager`, `foot`. The wide-screen layout depends on it.

- **Kicker.** `Chapter 2 · Page 1 of 7` on a page inside a chapter, counting the chapter's pages and not its overview; `Chapter 2` on a chapter overview; `Page 1 of 4` in research without chapters.
- **Breadcrumb.** Every page except the home page has one. It lists the pages above this one, each as a link, and ends with this page's title as plain text.
- **Contents rail (`nav.toc`).** Include it on a page with four or more sections, the home page included, and leave it out otherwise. It lists this page's own `<h2>` sections only. It never lists other pages, so adding a page to the research does not mean editing every existing page.
- **TL;DR.** Any page with a takeaway opens `<main>` with one. An overview page that only introduces its chapter does not need one.
- **Pager.** Previous and next follow the reading order through the whole research, across chapter boundaries. Leave out the link that does not exist: the first page has no previous, the last has no next. When previous and up would be the same page, as on the first page of a chapter, keep up and leave out previous. The home page has no pager.
- **Sources.** Every page that states facts from outside sources ends `<main>` with its own list. A reader checks a claim on the page where they read it. A page that cites nothing, such as a chapter overview, has no sources section; do not invent one.

## The home page

`index.html` at the top of the research folder. It has no breadcrumb and no pager, and its `kicker` reads `Research`. After the header, and the contents rail if it has one, it carries in this order:

1. **The answer,** when the research was asked as a question or feeds a decision: a `tldr` block whose label is `Answer`, giving the answer, how sure it is, and what would change it.
2. **What this research is for,** in a paragraph: the question as the user put it, and what was left out of scope.
3. **Contents.** For research with chapters, one block per chapter:

   ```html
   <section class="chapter">
     <h3><small>02</small><a href="02-short-name/index.html">[Chapter title]</a></h3>
     <p>[One sentence on what the chapter covers.]</p>
     <ul>
       <li><a href="02-short-name/page-name.html">[Page title]</a></li>
     </ul>
   </section>
   ```

   For research without chapters, the pages as cards (see below).
4. **The claims the answer rests on,** when the research feeds a decision: a table with one row for each claim, saying whether it held against a second source or rests on a single one.
5. **Gaps.** What was not covered, what could not be verified, what was read only through summaries, and where sources disagreed.
6. **Changes,** once the research has been added to or corrected: a dated list, newest first.

A chapter's own `index.html` introduces the chapter and lists its pages as numbered cards:

```html
<ol class="cards">
  <li><a href="page-name.html">[Page title]</a><p>[One line on what it covers.]</p></li>
</ol>
```

## Classes

| Class | On | Use |
|---|---|---|
| `crumbs` | `nav` | Breadcrumb at the top of the page |
| `page` | `header` | Holds the kicker, the `h1` and the lede |
| `kicker` | `p` | Small label above the title: where this page sits |
| `lede` | `p` | One-sentence summary under the title |
| `toc` | `nav` | Contents of this page; becomes a side rail on wide screens |
| `tldr` | `div` | The takeaway; starts with a `<b>` label such as `TL;DR` or `Answer` |
| `note` | `div` | An aside: an implementation note, a caveat, a warning |
| `cards` | `ol`, `ul` | A grid of cards. `ol` numbers them. A card holding a link is clickable as a whole |
| `big` | `span` in a card | A large value at the top of a card, such as `50%` |
| `chapter` | `section` | One chapter in the home page's contents |
| `checklist` | `ul` | Items shown with empty boxes |
| `sources` | `ul` | The page's list of sources |
| `pager` | `nav` | Previous, up and next links |
| `foot` | `p` | The dated line at the bottom |

Tables, lists, headings, `<code>` and `<pre>` need no class. A table scrolls sideways by itself when it is too wide, and its first column is shown in bold, so put the thing each row is about in the first column.

## Diagrams

Draw a diagram when it shows something the reader would otherwise have to assemble from prose: how parts connect, what happens in what order, how states change, where something sits on a scale. Do not draw a diagram of the research's own structure, such as a map of its chapters; the contents already show that. If a sentence or a table says it as well, use the sentence or the table.

Diagrams are inline SVG, drawn by hand, inside a `<figure>`:

```html
<figure id="request-path">
  <svg class="dg" width="360" viewBox="0 0 360 120" role="img" aria-label="[One sentence saying what the diagram shows.]">
    <defs>
      <marker id="ah-request-path" markerWidth="7" markerHeight="7" refX="7" refY="3.5" orient="auto"><path d="M0,0 L7,3.5 L0,7 z"/></marker>
    </defs>
    <line class="edge" x1="150" y1="60" x2="210" y2="60" marker-end="url(#ah-request-path)"/>
    <text class="sm" x="180" y="52" text-anchor="middle">calls</text>
    <rect class="box" x="10" y="40" width="140" height="40" rx="8"/>
    <text x="80" y="64.5" text-anchor="middle">Client</text>
    <rect class="box-acc" x="210" y="40" width="140" height="40" rx="8"/>
    <text class="b" x="280" y="64.5" text-anchor="middle">Gateway</text>
  </svg>
  <figcaption>[What the reader should take from the picture.]</figcaption>
</figure>
```

- **Set `width` to the viewBox width.** The diagram then always shows at its drawn size, and on a screen narrower than the diagram the figure scrolls sideways. Without `width` it stretches to fill the column and the text becomes huge.
- **Keep a diagram no wider than 760,** the width of the text column, or it scrolls sideways on a desktop screen too. Up to about 560 it also fits a tablet without scrolling.
- **Colour comes from classes, never from `fill=""` or `stroke=""` attributes.** The classes follow light and dark mode; a literal colour is unreadable in one of them. That includes `fill="none"`: `edge` and `frame` already have no fill.
- **Give every marker an id that is unique on the page,** such as `ah-` plus the figure's id. Two markers with the same id on one page break each other.
- **Every figure has an `aria-label` and a `<figcaption>`.** The label says what the diagram shows; the caption says what to take from it.
- **Keep to about a dozen boxes and about twenty arrows.** Beyond that, hand-placed boxes start to overlap and arrows cross text, and nothing reports it. Split a larger diagram into two, or use a table.
- **Lay it out on a grid.** Choose columns and rows first, give boxes in the same column the same `x` and `width`, and space rows evenly. Draw arrows from the edge of one box to the edge of the next, and check by arithmetic that no arrow passes through a box or a label and that no two boxes or labels overlap. A box that many arrows meet can be made wide, so that each arrow has its own place along its edge.
- **Size boxes to their text.** Text is 13px; allow about 7.5px for each character plus 24px of padding. Small text (`sm`) is 11.5px; allow about 6.5px for each character. A label of more than about 24 characters wants two lines or a shorter wording. For one line in a 40px box the baseline is the box's middle plus 4.5; for two lines use a 48px box with baselines at its top plus 20 and plus 36.
- **Arrows.** A straight arrow is a `<line>`; one that has to turn a corner is a `<path>` of horizontal and vertical runs, such as `d="M460 330 H100 V250"`. The arrowhead draws about 10px long, so keep arrows longer than about 30px. For traffic in both directions between two boxes, draw two parallel arrows about 40px apart, one each way.
- **Arrow labels.** Label an arrow when its meaning is not obvious, and leave it bare when the source gives no condition. Put the label about 8px above a horizontal arrow, or about 7px to one side of a vertical one (`text-anchor="end"` on the left). A label must not touch any line; where it has to sit on one, put a `mask` rectangle behind it.
- **Start and end points** of a state diagram are small circles with class `shape`.
- **Draw arrows before boxes** in the markup, so that a box covers the end of a line that runs slightly long.
- **Keep everything inside the viewBox,** with a few pixels to spare for strokes. Anything drawn outside it is cut off.

| Class | Use |
|---|---|
| `dg` | On every `<svg>`: sets the font and the text colour |
| `box` | An ordinary box (`rect`, `circle`, `ellipse`) |
| `box-acc` | The one box the diagram is about |
| `frame` | An outline with no fill, such as a container or a screen |
| `edge` | An ordinary line or arrow |
| `edge-acc` | The one line the diagram is about; give its `<marker>` `class="acc"` so the arrowhead matches |
| `dash` | Added to an edge or frame to make it dashed |
| `band` | A shaded range, such as a recommended zone on a scale |
| `band-alt` | A second, outlined range |
| `shape` | A solid filled shape: a silhouette, or the start dot of a state diagram |
| `mask` | A `rect` in the page colour, drawn behind a label that sits on a line |
| `b` | Bold text |
| `sm` | Small, muted text: arrow labels and second lines |
| `hd` | Small capitals: column or lane headings |
| `t-acc`, `t-bad` | Accent-coloured text, and warning-coloured text |

Use `box-acc`, `edge-acc` and `t-acc` for one thing per diagram. If everything is emphasised, nothing is.
