## Uploading Metadata
The system stores ISO XML metadata records in order to power its search results.
All metadata documents must have a `<gmd:fileIdentifier>` tag containing either a
`<gco:CharacterString>` or a `<gmx:Anchor>` tag with the identifier. For example:

```
<?xml version="1.0" encoding="UTF-8"?>
<gmi:MI_Metadata xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gmi="http://www.isotc211.org/2005/gmi">
  ...
  <gmd:fileIdentifier>
    <gco:CharacterString>[IDENTIFIER]</gco:CharacterString>
  </gmd:fileIdentifier>
  ... 
</gmi:MI_Metadata>  
```

Optionally, the record can also have a `<gmd:parentIdentifier>` tag (also containing
either a `<gco:CharacterString>` or a `<gmx:Anchor>` tag) to indicate that the record is
a child of another. In this case, the `parentIdentifier` of the child record must match
the `fileIdentifier` OR the `doi` of the parent record verbatim. For example:

```
<?xml version="1.0" encoding="UTF-8"?>
<gmi:MI_Metadata xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gmi="http://www.isotc211.org/2005/gmi">
  ...
  <gmd:fileIdentifier>
    <gco:CharacterString>[CHILD'S FILE IDENTIFIER]</gco:CharacterString>
  </gmd:fileIdentifier>
  <gmd:parentIdentifier>
    <gco:CharacterString>[PARENT'S FILE IDENTIFIER]</gco:CharacterString>
  </gmd:parentIdentifier>
  ... 
</gmi:MI_Metadata>  
```

These documents can be uploaded, retrieved, and deleted from the system using REST-style
requests around the `/onestop/api/metadata` resource endpoint.

HTTP Method | Endpoint                                  | Body      | Action
------------|-------------------------------------------|-----------|--------------------------
POST        | /onestop/api/metadata                     | ISO XML   | Upload a metadata record <sup>[1](#postfootnote)</sup>
GET         | /onestop/api/metadata/[fileIdentifier]/   | (none)    | Retrieve a metadata record <sup>[2](#getfootnote)</sup>
DELETE      | /onestop/api/metadata/[fileIdentifier]/   | (none)    | Delete a metadata record <sup>[2](#getfootnote)</sup><sup>,</sup><sup>[3](#delfootnote)</sup>

- <a href="postfootnote">1</a>: Note that POSTing an XML record with the same fileIdentifier as a previously-POSTed record will result in replacing that record.
- <a href="getfootnote">2</a>: The trailing `/` in URLs which include fileIdentifiers is important if the fileIdentifier includes any `.` characters.
- <a href="delfootnote">3</a>: Note that DELETEing a collection-level metadata record will result in the deletion of all associated granules too. Use of this endpoint for facilitating collection-level metadata updates should be limited to breaking changes that require a re-upload of granules -- such as a fileIdentifier change.

## Indexing Metadata for Search
Some sample metadata load processes are available.  For example, on the command line you can run:

>gradle etlDEMToLocalApi

Once some metadata documents have been uploaded into the system, you can trigger the indexing process to
make them searchable. This process will correlate child records with their parents and index them such that
any indexed values provided in the child will override those in the parent, while any values not present in
the child will be inherited from the parent.

The indexing can be triggered by sending an emtpy `GET` or `PUT` request to `/onestop/api/admin/reindex`