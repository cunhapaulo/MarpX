# MarpX

Marp themes still created with beauty and simplicity in mind.
This is Marp Style 2.0

> **MarpX** — Beautiful, semantic, and powerful themes for Marp presentations.
> MarpX is the result of an effort to expand, redesign, optimize and improve my first Marp slide theme composition initiative [Marpstyle](https://github.com/cunhapaulo/marpstyle). One may say MarpX is Marpstyle 2.0.

## Overview

**MarpX** is a comprehensive suite of advanced, visually appealing, and highly customizable themes and utilities for [Marp](https://marp.app/), the Markdown presentation ecosystem.  
Designed for educators, researchers, and professionals, MarpX enables the creation of visually stunning, semantically rich, and accessible presentations with minimal effort.

## A very basic presentation file in MarpX:

```markdown
---

title: Presentation title
author: Author´s name
description: Description of its contents
keywords: keyword 1, keyword 2, keyword3

marp: true
theme: church
transition: fade
size: 16:9
lang: en
math: mathjax
paginate: true

header: Text in headers.
footer: "[Back to the beginning](#1)"

---

<!-- _class: title-academic -->

![bg left:33% h:100% saturate:1.1](https://images.pexels.com/photos/32069725/pexels-photo-32069725.jpeg)

<div class="title">Presentation title</strong> </div>
<div class="subtitle">Presentation subtitle </div>
<div class="author">Author´s name</div>
<div class="organization">Organization</div>
<div class="date">Date and time </div>

---

<!-- _class: title -->

# Presentation Title
## Presentation Subtitle

---

<!-- _class: chapter -->

# Chapter´s text
## Chapter´s subtext

---

# Header of a multicolumn slide

<div class="multicolumn"><div>
  
  ## First column
  Text.

</div><div>

  ## Second column
  More text.

</div><div>

  ## Third column
  Even more text.

</div></div>

---

<!-- _class: references -->

# Referencess
```

## Key Features in Tags (in alphabetic order)

| Item                                                                               | Marcador                                                             |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [Boxes](https://cunhapaulo.github.io/marpx/examples/howto.html#13)                 | `<box></box>` or `<span class="box"></span>`                         |
| [Black or White Slides](https://cunhapaulo.github.io/marpx/examples/howto.html#35) | `<!-- _class: "black-slide" -->` or `<!-- _class: "white-slide" -->` |
| [Callouts](https://cunhapaulo.github.io/marpx/examples/howto.html#31)              | `<div class="callout"></div>`                                        |
| [Containers](https://cunhapaulo.github.io/marpx/examples/howto.html#39)            | `<div class="container"></div>`                                      |
| [Multicolumn](https://cunhapaulo.github.io/marpx/examples/howto.html#19)           | `<div class="multicolumn" valign="center" align="center">`           |
| [Notes](https://cunhapaulo.github.io/marpx/examples/howto.html#37)                 | `<div class="notes"></div>`                                          |
| [Quotes](https://cunhapaulo.github.io/marpx/examples/howto.html#29)                | `<!-- _class: "quote" -->` or `<!-- _class: "quote dark" -->`        |
| [References](https://cunhapaulo.github.io/marpx/examples/howto.html#33)            | `<!-- _class: "references" -->`                                      |
| [Title](https://cunhapaulo.github.io/marpx/examples/howto.html#5)                  | `<!-- _class: "title" -->` or `<!-- _class: "title-academic" -->`    |
| [TOC](https://cunhapaulo.github.io/marpx/examples/howto.html#9)                    | `<!-- _class: "toc" -->`                                             |
| [Transition Slide](https://cunhapaulo.github.io/marpx/examples/howto.html#11)      | `<!-- _class: "chapter" -->`                                         |
| [Videos](https://cunhapaulo.github.io/marpx/examples/howto.html#21)                | `<video controls height="400px"></video>`                            |

## References (IMPORTANT!)

Try the Reference Guide that shows most of the special canonical slide types in Marpx!

[![Reference Guide](./examples/front-slide/howto.png)](https://cunhapaulo.github.io/marpx/examples/howto.html)

## 🚀 Key Features

- **Multiple Slide Types:** Effortlessly create title, chapter, agenda, references, quotes, end/thank you, and other specialized slides.
- **Semantic Slide Classes:** Use intuitive Markdown comments (e.g., `<!-- _class: chapter -->`) to switch slide layouts and styles.
- **Multi-Column Layouts:** Easily build slides with flexible columns and grid-based layouts.
- **Advanced Table Styling:** Enjoy beautiful, readable tables with zebra striping, hover effects, and responsive design.
- **Custom Quotes:** Unified quote system with alternative styles (e.g., `quote dark`) for emphasis and variety.
- **References Section:** Dedicated formatting for bibliographies and reference slides, supporting academic standards.
- **Branding Support:** Seamlessly add logos, copyright, and custom footers.
- **Responsive and Scalable:** Optimized for FullHD, 16:9, and 4:3 aspect ratios.
- **Google Fonts Integration:** Modern, readable font choices for every context.
- **Accessible Colors:** Carefully curated palette for clarity, contrast, and accessibility.
- **Easy Customization:** Modify variables and classes to match your institution or personal style.

# Available MARPX Themes

Here you´ll find examples of the available themes. Click on the picture to open a corresponding PDF example.
|                                                                                                                           |
| :------------------------------------------------------------------------------------------------------------------------ |
| <h3> **Sparta** - In honor of Sparta from Greece </h3>                                                                    |
| [![Style Sparta](./examples/front-slide/sparta.png)](https://cunhapaulo.github.io/marpx/examples/sparta.html)             |
| <h3> **Socrates** - In honor of Σωκράτης - Socrates (469–399 B.C.E.) </h3>                                                |
| [![Style Socrates](./examples/front-slide/socrates.png)](https://cunhapaulo.github.io/marpx/examples/socrates.html)       |
| <h3> **Copernicus** - In honor of Niklas Koppernigk - Nicolaus Copernicus (1473–1543) </h3>                               |
| [![Style Copernicus](./examples/front-slide/copernicus.png)](https://cunhapaulo.github.io/marpx/examples/copernicus.html) |
| <h3> **Galileo** - In honor of Galileu Galilei (1564–1642) </h3>                                                          |
| [![Style Galileo](./examples/front-slide/galileo.png)](https://cunhapaulo.github.io/marpx/examples/galileo.html)          |
| <h3> **Hobbes** - In honor of Thomas Hobbes (1588 - 1679) </h3>                                                           |
| [![Style Hobbes](./examples/front-slide/hobbes.png)](https://cunhapaulo.github.io/marpx/examples/hobbes.html)             |
| <h3> **Newton** - In honor of Sir Isaac Newton (1642 - 1727) </h3>                                                        |
| [![Style Newton](./examples/front-slide/newton.png)](https://cunhapaulo.github.io/marpx/examples/newton.html)             |
| <h3> **Einstein** - In honor of Albert Einstein (1879–1955) </h3>                                                         |
| [![Style Einstein](./examples/front-slide/einstein.png)](https://cunhapaulo.github.io/marpx/examples/einstein.html)       |
| <h3> **Gropius** - In honor of Walter Gropius (1883-1969) </h3>                                                           |
| [![Style Gropius](./examples/front-slide/gropius.png)](https://cunhapaulo.github.io/marpx/examples/gropius.html)          |
| <h3> **Church** - In honor of Alonzo Church (1903-1995) </h3>                                                             |
| [![Style Church](./examples/front-slide/church.png)](https://cunhapaulo.github.io/marpx/examples/church.html)             |
| <h3> **Gödel** - In honor of Kurt Gödel (1906-1978) </h3>                                                                 |
| [![Style Gödel](./examples/front-slide/gödel.png)](https://cunhapaulo.github.io/marpx/examples/gödel.html)                |
| <h3> **Berlin** - In honor of Isaiah Berlin (1909–1997) </h3>                                                                 |
| [![Style Gödel](./examples/front-slide/berlin.png)](https://cunhapaulo.github.io/marpx/examples/berlin.html)                |



# Hall of Contributions from Collaborators

|                                                                                                            |
| :--------------------------------------------------------------------------------------------------------- |
| <h3> **Lorca** - In honor of Federico García Lorca (1898 - 1936)  <br> By [Ernesto Serrano](https://github.com/erseco) (Las Palmas de Gran Canaria, Spain) </h3>                                    |
| [![Style Lorca](./examples/front-slide/lorca.png)](https://cunhapaulo.github.io/marpx/examples/lorca.html) |

## 📦 Getting Started

### 1. Config your environment to use MarpX themes

1. In case you want to install the theme files locally, for possible use without internet access, proceed as follow:

   - **Clone or Download** this repository, specially the the files in the `themes` directory (folder), to your local drive, in a very well know directory (folder);
   - When using `VScode`, configure the code-workspace file to indicate exactly where the theme files are. Remember that there is always the possibility of these theme files being downloaded from the Internet:

   Example of a locally stored theme `code-workspace` config file:

   ```json
   {
     "folders": [
       {
         "path": "."
       }
     ],
     "settings": {
       "markdown.marp.themes": [
			"./themes/marpx.css",
			"./themes/berkeley.css",
			"./themes/berlin.css",
			"./themes/cantor.css",
			"./themes/copernicus.css",
			"./themes/church.css",
			"./themes/einstein.css",
			"./themes/frankfurt.css",
			"./themes/galileo.css",
			"./themes/gauss.css",
			"./themes/gödel.css",
			"./themes/gropius.css",
			"./themes/haskell.css",
			"./themes/hobbes.css",
			"./themes/lorca.css",
			"./themes/newton.css",
			"./themes/pascal.css",
			"./themes/socrates.css",
			"./themes/sparta.css",
			"./themes/temp.css",
       ]
     }
   }
   ```

2. In case you don´t want the burden of downloading anything and use the themes directly from the Internet, proceed as follows.

   - Config your VScode code-workspace config file to indicate exactly where the theme files are (Internet).

   Internet stored themes `code-workspace` config:

   ```json
   {
     "folders": [
       {
         "path": "."
       }
     ],
     "settings": {
       "markdown.marp.themes": [
			"https://cunhapaulo.github.io/marpx/themes/marpx.css",
			"https://cunhapaulo.github.io/marpx/themes/berkeley.css",
			"https://cunhapaulo.github.io/marpx/themes/berlin.css",
			"https://cunhapaulo.github.io/marpx/themes/cantor.css",
			"https://cunhapaulo.github.io/marpx/themes/copernicus.css",
			"https://cunhapaulo.github.io/marpx/themes/church.css",
			"https://cunhapaulo.github.io/marpx/themes/einstein.css",
			"https://cunhapaulo.github.io/marpx/themes/frankfurt.css",
			"https://cunhapaulo.github.io/marpx/themes/galileo.css",
			"https://cunhapaulo.github.io/marpx/themes/gauss.css",
			"https://cunhapaulo.github.io/marpx/themes/gödel.css",
			"https://cunhapaulo.github.io/marpx/themes/gropius.css",
			"https://cunhapaulo.github.io/marpx/themes/haskell.css",
			"https://cunhapaulo.github.io/marpx/themes/hobbes.css",
			"https://cunhapaulo.github.io/marpx/themes/lorca.css",
			"https://cunhapaulo.github.io/marpx/themes/newton.css",
			"https://cunhapaulo.github.io/marpx/themes/pascal.css",
			"https://cunhapaulo.github.io/marpx/themes/socrates.css",
			"https://cunhapaulo.github.io/marpx/themes/sparta.css",   
       ]
     }
   }
   ```

### 2. **Reference** one of the available themes in your slide deck in Markdown:

Once you've configured the location of the theme files, the next step is to create your slidedeck.

The first thing to do in your file is to create the header section in YAML:

```markdown
---
title: How to use MarpX Special Tags
author: Paulo Cunha
description: Canonical use of marpx theme
keywords: [Marp, MarpX, Gödel, Paulo Cunha]

header:
footer: "[`Back to Contents`](#2)"

marp: true
theme: gödel
paginate: true
transition: none

size: 16:9
lang: en
math: mathjax
---
```

### 3. **Create** a Title slide like this:

```html
---
<!-- _class: title-academic -->
<!-- _backgroundColor: white  -->

![bg left:33%](Socrates_Louvre.jpg)

<div class="title">Western Philosophy from Athens</div>
<div class="subtitle">From nature to the being</div>
<div class="author">Socrates (Σωκράτης)</div>
<div class="date">Athenas, 390 b.C.</div>
<div class="organization">Ágora, the Assembly of the Polis</div>
---
```

### 4. **Use semantic classes** in your slides to unlock advanced layouts:

```html
---
<!-- _class: chapter -->
# Chapter Title
---

<!-- _class: quote dark -->

> "A beautiful quote." ---
```

### 5. **Export** your presentation using Marp CLI, VS Code extension, or Marp web tools.

When all has been said and done, export your slide-deck to one of the available formats (PDF, HTML, PowerPoint, PNG, etc. )

## ✍️ Lecture note-taker for HTML exports

Optionally, an HTML export can be turned into a note-taking surface: write on
the slides and on inserted blank pages with pen, highlighter, selector, laser
and eraser, save the notes to a file and load them back, or print the annotated
deck to PDF. It is plain JavaScript and CSS inlined into the HTML file, works
offline from `file://` and has no runtime dependencies.

```bash
marp deck.md --html -o deck.html
node .cmd/inject-annotator.mjs deck.html   # or: ... deck.html deck.notes.html
```

Open the HTML file and press `A` (or the pencil button, top right) to switch
annotate mode on. Notes are never stored automatically: save them with the save
button or `Ctrl/Cmd+S` (`<deck-title>-notes.json`), and the page warns before
closing with unsaved notes. Shortcuts, file format and design:
[docs/note-taker.md](docs/note-taker.md).

## 🛠️ Customization

- **Theme Variables:**  
  Tweak colors, fonts, and layout variables in the CSS to match your branding or preferences.
- **Slide Classes:**  
  Combine multiple classes (e.g., `<!-- _class: quote dark -->`) for even more control.

## 💡 Interesting new features

### **Different title slides**:

| Usual style                                                                                                                        | Academic style                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| <img width="427" height="240" alt="image" src="https://github.com/user-attachments/assets/ac44a7ed-dd55-420c-bd3a-b896322c363e" /> | <img width="427" height="240" alt="image" src="https://github.com/user-attachments/assets/87620e8f-c6c5-42e4-b4e3-5a77d8644ed6" /> |

### New alignment possibilities:

| **Autonumbering** captions                                                                                                         | **Vertical-center alignment**                                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| <img width="427" height="240" alt="image" src="https://github.com/user-attachments/assets/20fc8710-f045-4b4c-8d83-5cb860bd6913" /> | <img width="427" height="240" alt="image"  src="https://github.com/user-attachments/assets/c5883ea2-b478-4bfe-83e7-9860045b5592" /> |

### Dark mode for **quote slides** (`<!-- _class: quote dark -->`):

| Normal mode quote                                                                                                                  | Dark mode quote                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| <img width="427" height="240" alt="image" src="https://github.com/user-attachments/assets/82f587c9-61a6-428b-9625-1baee419300a" /> | <img width="427" height="240" alt="image" src="https://github.com/user-attachments/assets/7587a71e-018e-4577-89a2-f7373dfefa00" /> |

## 🙏 Credits

- Inspired by the [Marp](https://marp.app/) project and its contributors.
- Inspired by the work of [marp-template-hsmw](https://git.hs-mittweida.de/marp/marp-template-hsmw). Herzlichen Dank!
- Uses [Google Fonts](https://fonts.google.com/) for typography.
- Thanks to the open-source community for feedback, inspiration, and contributions.
- Special thanks to all educators, researchers, and professionals who value clarity and beauty in their presentations.

## 👤 Authorship

**MarpX** is authored and maintained by [Paulo Cunha](https://github.com/cunhapaulo), 2025.

For questions, suggestions, or contributions, please open an issue or pull request on GitHub.

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
