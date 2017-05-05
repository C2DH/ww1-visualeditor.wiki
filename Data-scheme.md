# intro

in this page you can find the _data scheme_ proposal related to the single _documents_ saved in [Miller](https://github.com/C2DH/miller)

# documents 

### types

|type|description|
|---|---|
Person|a relevant person|
Place|a relevant place|
Event(?)|an event with an exact date|
Letter|an image containing text as a letter|
Telegram/Official document|an image containing text of an official document|
Picture|an image|
Physical objects|an image representing a physical objects|
Video|a video|
Audio|an audio|
Doc (pdf,txt)|a generic document|

### properties

|property|example|description|
|---|---|---|
|type|`string` person|which type of document|
|id|`number` 26|an unique id|
|attachment|`string` /img.jpg|url of the resource|
|date|`date` 27/24/1918|the date which the document refers to|
|coordinates|`array` [lng,lat]|latitude and longitude|
|title [en,fr,de]|`object` this is a title |the title of the document|
|description [en,fr,de]|`object` this is a description |the description of the document|
|rights|`string` creative commons|the license type|
|downloadable|`boolean` true|if a document is downloadable|
|publisher|`string` national military museum|the owner of the document|
|transcription|`string` this is a transcription|if the document contains text|
|place_type|`string` bombing| the kind of place (bombing, cemetery, etc)|

### types vs properties

|type|id|attachment|date|coordinates|title [en,fr,de]|description [en,fr,de] |rights|downloadable|publisher|transcription|place_type|
|---|---|---|---|---|---|---|---|---|---|---|---|
Person|:heavy_check_mark:|:heavy_multiplication_x:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Place|:heavy_check_mark:|:heavy_multiplication_x:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_check_mark:|
Event|:heavy_check_mark:|:heavy_multiplication_x:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Letter|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Telegram|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Picture|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Physical objects|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|
Video|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Audio|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_multiplication_x:|
Doc (pdf,txt)|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_check_mark:|:heavy_check_mark:|:heavy_minus_sign:|:heavy_multiplication_x:|:heavy_multiplication_x:|

### relation

|source|target|
|---|---|
|document|document|
|document|tag|

# story

### tags (three languages?)

|tag|description|
|---|---|
Static|a generic static page (about, terms, etc)|
Theme|the theme main page|
Chapter|a single chapter of a theme|
Educational|an education page|
Death|type of theme|
...|type of theme|

### properties

|property|example|description|
|---|---|---|
|id|`number` 26|an unique id|
|title [en,fr,de]|`object` this is a title |the title of the document|
|description [en,fr,de]|`object` this is a description |the description of the document|
|cover|`number` 234|a document ID|
|content|`string` this is content |free text but we will use YAML format|

### relation

|source|target|
|---|---|
|story|story|
|story|tag|