UCLDC: strategizing on harvesting of complex objects
2015-02-19

![](https://github.com/ucldc/ucldc-docs/wiki/structMap.jpg)
 
==
 
ATTENDEES: Barbara, Brian, Mark, Adrian
 
NOTES:
 
We outlined or goal for summer 2015, and sketched out what needs to be developed to pull this off:
 
 * A "manifest"/inventory file will be generated, once objects in Nuxeo are designated either for publication or preservation:
   * For publication in Calisphere, this will likely need to be a custom feed
   * For preservation in Merritt, this would be an ATOM feed
 
 * ~~The harvester then use the inventory, to extract XML from Nuxeo -- comprising the complex objects~~    
 
 * ~~The XML would be converted to a JSON record.~~  The record would preserve the parent/child-level hierarchy. Would specifically need the following -- sort of a lightweight equivalent to a METS structmap (sequencing of components would be handled by JSON):
    * Title
    * ~~File reference and location~~ [BT: not sure we need this]
    * ID/Key
 
 * The JSON records (and related files) would be submitted to Merritt, through the ATOM feed.  For each object:
    * The parent-level metadata for the object would get mapped to Merritt ERC/Kernel elements
    * The JSON record itself would also deposited with the object, as an artifact; that JSON output documents the object structure and hierarchy
    * **There will be a 1:1 mapping of Nuxeo Documents of our custom document types to Merritt.**  *Files that are directly attached to a given Nuxeo document will go to the Merritt object.*  Component files that are inside the "folder" of the parent object will end as their own object (referenced from the JSON record/structal map)
 
 * The JSON record would be exposed to DPLA for harvesting. [seems to contradict the next statement]
    * The parent-level metadata for the object would only be surfaced to DPLA
 
 * The JSON record ~~would~~ could be pushed to CouchDB, and maintained as a complete record there (preserving the parent/child-level hierarchy and structure of the object). **[BT or it could just go in S3]**
 * Elements of the JSON record would also be pushed to Solr; we would strip out the structural information, and only pass forward discovery metadata from the component-level
    * The metadata would then be made available for indexing in Calisphere
    * The metadata would also be surfaced through the Calisphere viewer application
    * We would need to beef up the Calisphere viewer application, to be aware of the JSON record in CouchDB (?), in order to present the sequence of components