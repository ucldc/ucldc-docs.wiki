# Deep Harvesting Protocol

The media json file is used for the "deep harvesting" of object content into media servers for images, audio, or video from DAMS such as the UCLDC Nuxeo Shared DAMS.  Every object in Nuxeo that is harvested into Calisphere will have a `-media.json` file.  Deep harvesting should be designed in a way that it is decoupled from Nuxeo and so that it is possible to incorporate other content sources, such as legacy OAC METS, and potentially local campus DAMS.

## filename

The file name will key off of the object ID in the public interface/solr index. (or, keyed off the `id:` on the root content division -- then the URL to the json would need to get into the solr index)

### file extension

id-`media.json`

## content division

example content division for a simple image object
```js
{ 
  'href': 'full path to master image (tiff)',
  'id': 'globally unique identifier (for example nuxeo object id)',
  'label': 'label to display and index in solr'
}
```

Default format is image, but other formats may be specified (`video`, `audio` or `file`)
```js
{
  'format': 'video',
  'href': 'path to access transcoded mp4 file',
  'id': 'video id on streaming server',
  'label': 'vacation video'
}
```

## complex object support

For a complex object, include a `structMap:` property that has an array of content divisions as a value.

```js
{
 'id': '...',
 'href': '...',
 'label': '...',
 'structMap': [],
}
```

The array will be a series of content divisions.  No nesting of `sturctMap:` is supported in the first version of the protocol.

## indexing

in solr, add two new fields

 * `structmap_url` The URL to `structMap.json` (if the url can be computed based on calisphere ID, then is this needed?)
 * `structmap_text` all the words from `label:` in the JSON

## see also
[structMap meeting](structMap meeting)