## intro

Each chapter structure will be defined by a YAML formatted file.
The `modules` properties will contains and array of modules described below
```YAML
modules:
  - module: text
    ...
  - module: gallery
    ...
  - module: text_map
    ...
```
## text

```YAML
module: text
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
text:
  position: left | center | right
  color: #000
  content: 
    en: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    fr: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    de: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
mobile: true
```
## object

```YAML
module: object
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
type: image | video | etc
id: 234
size: small | medium | big
position: left | center | right
caption:
  en: this is a caption
  fr: this is a caption
  de: this is a caption
bbox: [x1,y1,x2,y2]
mobile: true
```
## gallery

```YAML
module: gallery
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
objects:
  - id: 234
    type: image | video | etc
    bbox: [x1,y1,x2,y2]
    caption:
      en: this is a caption
      fr: this is a caption
      de: this is a caption
    order: 0
  - id: 584
    type: image | video | place | etc
    bbox: [x1,y1,x2,y2]
    caption:
      en: this is a caption
      fr: this is a caption
      de: this is a caption
    order: 1
layout: grid | slideshow | masonry
caption:
  en: this is a caption
  fr: this is a caption
  de: this is a caption
mobile: true
```
## map

```YAML
module: map
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
objects:
  - id: 234
    type: place
    coordinates: [lng,lat]
    date: 01/01/1914
  - id: 439
    type: place
    coordinates: [lng,lat]
    date: 27/01/1914
animated: true
caption:
  en: this is a caption
  fr: this is a caption
  de: this is a caption
mobile: true
```
## text + object

```YAML
module: text_object
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
text:
  color: #000
  content:
    en: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    fr: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    de: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
object:
  type: image | video | etc
  id: 234
  size: small | medium | big
  caption:
    en: this is a caption
    fr: this is a caption
    de: this is a caption
  bbox: [x1,y1,x2,y2]
layout: text-object | object-text
mobile: true
```
## text + gallery

```YAML
module: text_gallery
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
    overlay: rgba(245,31,24,0.6)
text:
  color: #000
  content:
    en: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    fr: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    de: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
gallery:
  objects:
    - id: 234
      type: image | video | etc
      bbox: [x1,y1,x2,y2]
      caption:
        en: this is a caption
        fr: this is a caption
        de: this is a caption
      order: 0
    - id: 584
      type: image | video | etc
      bbox: [x1,y1,x2,y2]
      caption:
        en: this is a caption
        fr: this is a caption
        de: this is a caption
      order: 1
  layout: grid | slideshow | masonry
  caption:
    en: this is a caption
    fr: this is a caption
    de: this is a caption
layout: text-gallery | gallery-text
mobile: true
```
## text + map

```YAML
module: text_map
background:
  color: #fff
  object:
    id: 234
    type: image
    bbox: [x1,y1,x2,y2]
  overlay: rgba(245,31,24,0.6)
text:
  color: #000
  content:
    en: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    fr: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
    de: > ## Oris ipse Cretenque

        Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
        Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
        iacit inquit letale, init ipsa.
map:
  objects:
    - id: 234
      type: place
      coordinates: [lng,lat]
      date: 01/01/1913
    - id: 439
      type: place
      coordinates: [lng,lat]
      date: 27/01/1914
  animated: true
layout: text-map | map-text
mobile: true
```