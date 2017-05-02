{:toc}

## text

```YAML
---
module: text
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
text:
  position: left | center | right
  color: #000
  content: > ## Oris ipse Cretenque

            Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
            Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
            iacit inquit letale, init ipsa.

            1. Aequora nostroque est erat
            2. Pelle fugisse tenebris prohibes coniunx ingenti lanient
            3. Damnarat gradere

            Me cladi in *lucoque*, cortex mea creditur memoro adpositis adeo. Tibi hoc pia,
            et cum non **ensis fuit est** Ampycides ulla? Mox adit. Ubi poenas atque gaudet
            crepuscula quarum gravidamque ponto amnis induere.
mobile: true
---
```
## object

```YAML
---
module: object
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
type: image | video | etc
id: 234
size: small | medium | big
position: left | center | right
caption: this is a caption
bbox: [x1,y1,x2,y2]
mobile: true
---
```
## gallery

```YAML
---
module: gallery
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
objects:
  - id: 234
    type: image | video | etc
    bbox: [x1,y1,x2,y2]
    caption: this is a caption
    order: 0
  - id: 584
    type: image | video | place | etc
    bbox: [x1,y1,x2,y2]
    caption: this is another caption
    order: 1
layout: grid | slideshow | masonry
caption: this is a caption
mobile: true
---
```
## map

```YAML
---
module: map
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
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
caption: this is a caption
mobile: true
---
```
## text + object

```YAML
---
module: text_object
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
text:
  color: #000
  content: > ## Oris ipse Cretenque

            Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
            Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
            iacit inquit letale, init ipsa.

            1. Aequora nostroque est erat
            2. Pelle fugisse tenebris prohibes coniunx ingenti lanient
            3. Damnarat gradere

            Me cladi in *lucoque*, cortex mea creditur memoro adpositis adeo. Tibi hoc pia,
            et cum non **ensis fuit est** Ampycides ulla? Mox adit. Ubi poenas atque gaudet
            crepuscula quarum gravidamque ponto amnis induere.
object:
  type: image | video | etc
  id: 234
  size: small | medium | big
  caption: this is a caption
  bbox: [x1,y1,x2,y2]
layout: text-object | object-text
mobile: true
---
```
## text + gallery

```YAML
---
module: text_gallery
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
text:
  color: #000
  content: > ## Oris ipse Cretenque

            Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
            Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
            iacit inquit letale, init ipsa.

            1. Aequora nostroque est erat
            2. Pelle fugisse tenebris prohibes coniunx ingenti lanient
            3. Damnarat gradere

            Me cladi in *lucoque*, cortex mea creditur memoro adpositis adeo. Tibi hoc pia,
            et cum non **ensis fuit est** Ampycides ulla? Mox adit. Ubi poenas atque gaudet
            crepuscula quarum gravidamque ponto amnis induere.
gallery:
  objects:
    - id: 234
      type: image | video | etc
      bbox: [x1,y1,x2,y2]
      caption: this is a caption
      order: 0
    - id: 584
      type: image | video | etc
      bbox: [x1,y1,x2,y2]
      caption: this is another caption
      order: 1
  layout: grid | slideshow | masonry
  caption: this is a caption
layout: text-gallery | gallery-text
mobile: true
---
```
## text + map

```YAML
---
module: text_map
background:
  color: #fff
  object:
    id: 234
    type: image
    opacity: 0.5
    bbox: [x1,y1,x2,y2]
text:
  color: #000
  content: > ## Oris ipse Cretenque

            Lorem markdownum delubraque lacrimae, fama **est nomine** omnia natumque,
            Penthea. [Ad vim](http://www.potitur.com/est) sanguineae fecerat armet; cum
            iacit inquit letale, init ipsa.

            1. Aequora nostroque est erat
            2. Pelle fugisse tenebris prohibes coniunx ingenti lanient
            3. Damnarat gradere

            Me cladi in *lucoque*, cortex mea creditur memoro adpositis adeo. Tibi hoc pia,
            et cum non **ensis fuit est** Ampycides ulla? Mox adit. Ubi poenas atque gaudet
            crepuscula quarum gravidamque ponto amnis induere.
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
---
```