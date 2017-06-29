# intro

in this page you can find the _data scheme_ proposal related to the single _documents_ and _stories_ saved in [Miller](https://github.com/C2DH/miller)

# documents 

### types (resources)

|type|type (json field)|description|
|---|---|---|
|entity|person|a relevant person|
|entity|organisation|a relevant organisation (political party)|
|entity|place|a relevant place|
|entity|event|an event with an exact date|
|entity|glossary|an relevant entity the user needs to know|
|image|image|a picture|
|image|correspondance|an image containing text as a letter|
|image|newspaper clipping|an image from a newspapaer|
|image|physical object|an image representing a physical object|
|image|other document|all the other images not in the previous types :) |
|video|video|a video|
|audio|audio|an audio|
|pdf|other document|a generic document|
|pdf|resource|a pdf to show just in the `resource` static page|

### properties

|property|format|example|description|
|---|---|---|---|
|type|`string`|`"person"`|which type of document|
|id|`number`|`24`|an unique id|
|slug|`string`|`"this-is-a-slug"`|url slug of the document|
|start_date|`date`|`27/04/1917`|the date which the document refers to and starts|
|end_date|`date`|`10/05/1919`|the date which the document refers to and ends|
|date|`object`|`{"en": "dead in 1918","fr": "mort en 1918","de": "tote im Jahre 1918"}`|'verbose' date|
|coordinates|`object`|`{"type": "Feature","geometry": {"type": "Point","coordinates": [125.6, 10.1]}}`|geojson object containing coordinates|
|title|`object`|`{"en": "this is a title","fr": "C'est un titre","de": "Das ist ein titel"}`|the title of the document|
|description|`object`|`{"en": "this is a description","fr": "C'est une desciption","de": "Dies ist eine Beschreibung"}`|the description of the document|
|ipr|`string`|`"creative commons"`|the license type|
|downloadable|`boolean`|`true`|if a document is downloadable|
|publisher|`object`|`{"name":"National Military Museum", "id":234}`|the owner of the document|
|transcription|`string`|`this is a transcription`|if the document contains text|
|place_type|`string`|`"bombing"`| the kind of place (bombing, cemetery, etc)|

### types vs properties

|type|id|slug|start_date|end_date|date|coordinates|title|description|ipr|downloadable|publisher|transcription|place_type|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
Person|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Organisation|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Place|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_check_mark:|
Event|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Glossary|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Letter|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Report|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Picture|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Physical objects|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Video|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Audio|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Doc|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|

### relation

|source|target|
|---|---|
|document|document|
|document|story|

# story

### properties

|property|format|example|description|
|---|---|---|---|
|id|`number`|`26`|an unique id|
|title|`object`|`{"en": "this is a title","fr": "C'est un titre","de": "Das ist ein titel"}`|the title of the document|
|description|`object`|`{"en": "this is a description","fr": "C'est une desciption","de": "Dies ist eine Beschreibung"}`|the description of the document|
|cover|`array`|`[235]`|a list of document IDs|
|overlay|`string`|`rgba(255,255,255,0.5)`|color and alpha of the cover overlay|
|color|`string`|`#fff`|text color|
|content|`string`|`module: text`|free text but we will use YAML format|

### tags

|tag|description|
|---|---|
static|a generic static page (about, terms, etc)|
theme|the theme main page|
chapter|a single chapter of a theme|
educational|an education page|
theme-death|death theme|
theme-[...]|type of theme|

### relation

|source|target|
|---|---|
|story|story|
|story|tag|