It's sort of like a [METS structMap](http://www.loc.gov/standards/mets/METSOverview.v2.html#structmap), but in `.json`, and without URLs.

For each "complex object" in Nuxeo/Calisphere, there will be a JSON file that has information about the image.

## filename

The file name will be keyed off of the object ID in the public interface.

## file extension

id-`structMap.json`

## file contents

The contain JSON document is a hash with an element `structMap` that has an array as its value.

```js
{
 'structMap': [],
 'id': ''
}
```

The array will be a series of content divisions
```js
{ 
  'id': 'image id on IIIF server',
  'label': 'label to display and index in solr'
}
```

Default format is image, but other formats may be specified ('video' or 'audio')
```js
{
  'format': 'video',
  'id': 'video id on streaming server',
  'label': 'vacation video'
}
```

## indexing

in solr, add two new fields

 * `structmap_url` The URL to `structMap.json` (if the url can be computed based on calisphere ID, then is this needed?)
 * `structmap_text` all the words from `label:` in the JSON

## see also
[structMap meeting](structMap meeting)