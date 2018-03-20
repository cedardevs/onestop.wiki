# **WIP**!!!

## Indexed ISO Metadata Fields
All of the following fields are indexed for every data type (collection and granule). Click the links for more information on each field (i.e., XPaths used for parsing, explanations of created fields, sub-fields in instances where the listed field is actually an object, etc.).
* [stagedDate](stageddate)
* [fileIdentifier](fileidentifier)
* [parentIdentifier](parentIdentifier)
* [doi](doi)
* [purpose](purpose)
* [status](status)
* [credit](credit)
* [hierarchyLevelName](hierarchylevelname)
* [title](title)
* [alternateTitle](alternatetitle)
* [description](description)
* [keywords](keywords-general--specific)
* [accessionValues](keywords-general--specific)
* [gcmd](keywords-general--specific){Science, ScienceServices, Locations, Instruments, Platforms, Projects, DataCenters, HorizontalResolution, VerticalResolution, TemporalResolution}
* [topicCategories](topiccategories)
* [temporalBounding](temporalbounding)
* [spatialBounding](spatialbounding)
* [isGlobal](isglobal)
* [acquisitionInstruments](acquisitioninstruments)
* [acquisitionOperations](acquisitionoperations)
* [acquisitionPlatforms](acquisitionplatforms)
* [dataFormats](dataformats)
* [links](links)
* [contacts](contacts)
* [creators](creators)
* [publishers](publishers)
* [thumbnail](thumbnail)
* [thumbnailDescription](thumbnaildescription)
* [creationDate](creationdate)
* [revisionDate](revisiondate)
* [publicationDate](publicationdate)
* [citeAsStatements](citeasstatements)
* [crossReferences](crossreferences)
* [largerWorks](largerworks)
* [useLimitation](uselimitation)
* [legalConstraints](legalconstraints)
* [accessFeeStatement](accessfeestatement)
* [orderingInstructions](orderinginstructions)
* [edition](edition)
* [dsmm](dsmm-values){Accessibility, DataIntegrity, DataQualityAssessment, DataQualityAssurance, DataQualityControlMonitoring, Preservability, ProductionSustainability, TransparencyTraceability, Usability, Average}
* [updateFrequency](updatefrequency)
* [presentationForm](presentationform)
* [services](services)

## Fields In Detail
### _All parsed fields are nullable unless otherwise stated._

#### `stagedDate`
* Unix timestamp of when ISO metadata record was ingested into a Staging index. This field exists entirely for internal management purposes. When the ETL job runs every 10 minutes, it updates the Search indices with any records from Staging that have a `stagedDate` value newer than the max value of what is in the respective Search index.

***

#### `fileIdentifier`
This field must be present.
> (/gmi:MI_Metadata/gmd:fileIdentifier/gco:CharacterString)[1]

***

#### `parentIdentifier`
Either path is ingested, in this order:
> (/gmi:MI_Metadata/gmd:parentIdentifier/gmx:Anchor)[1] 

> (/gmi:MI_Metadata/gmd:parentIdentifier/gco:CharacterString)[1]

***

#### `doi`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:identifier/gmd:MD_Identifier/gmd:code/gmx:Anchor[@title="DOI"])[1]

***

#### `purpose`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:purpose)[1]

***

#### `status`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:status/gmd:MD_ProgressCode/@codeListValue)[1]

***

#### `credit`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:credit)[1]

***

#### `hierarchyLevelName`
> (/gmi:MI_Metadata/gmd:hierarchyLevelName/gco:CharacterString)[1]

***

#### `title`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:title/gco:CharacterString)[1]

***

#### `alternateTitle`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:alternateTitle/gco:CharacterString)[1]

***

#### `description`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:abstract/gco:CharacterString)[1]

***

#### Keywords, General & Specific
##### `keywords`
##### `accessionValues`
##### GCMD Keywords
* gcmd{Science, ScienceServices, Locations, Instruments, Platforms, Projects, DataCenters, HorizontalResolution, VerticalResolution, TemporalResolution}

***

#### `topicCategories`
> /gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:topicCategory//gmd:MD_TopicCategoryCode

***

#### `temporalBounding`
The top level path of this object is:
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:extent/gmd:EX_Extent/gmd:temporalElement/gmd:EX_TemporalExtent/gmd:extent)[1]

Sub-fields in the table below are relative to the above path, except for `description` (full path given in this case). For fields listed twice, either path is accepted but the first path takes precedence.

| Sub-Field            | XPath |
|----------------------|-------|
| beginDate            | (./gml:TimePeriod/gml:beginPosition)[1] |
| beginDate            | (./gml:TimePeriod/gml:begin/gml:TimeInstant/gml:timePosition)[1] |
| beginIndeterminate   | (./gml:TimePeriod/gml:beginPosition/@indeterminatePosition)[1] |
| beginIndeterminate   | (./gml:TimePeriod/gml:begin/gml:TimeInstant/gml:timePosition/@indeterminatePosition)[1] |
| beginYear            | _This field is either parsed from `beginDate` or the text found in the path if it is a year further back than -292,275,055 (`beginDate` will be null in this case)._
| endDate              | (./gml:TimePeriod/gml:endPosition)[1] |
| endDate              | (./gml:TimePeriod/gml:end/gml:TimeInstant/gml:timePosition)[1] |
| endIndeterminate     | (./gml:TimePeriod/gml:endPosition/@indeterminatePosition)[1] |
| endIndeterminate     | (./gml:TimePeriod/gml:end/gml:TimeInstant/gml:timePosition/@indeterminatePosition)[1] |
| endYear              | _This field is either parsed from `endDate` or the text found in the path if it is a year further back than -292,275,055 (`endDate` will be null in this case)._
| instant              | (./gml:TimeInstant/gml:timePosition)[1] |
| instantIndeterminate | (./gml:TimeInstant/gml:timePosition/@indeterminatePosition)[1] |
| description          | (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:extent/gmd:EX_Extent/gmd:description/gco:CharacterString)[1]

***

#### `spatialBounding`
The top level path of this object is:
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:extent/gmd:EX_Extent/gmd:geographicElement/gmd:EX_GeographicBoundingBox)[1]

From here, the vertices of the bounding box (which is stored as a GeoJSON Polygon) are determined by `./gmd:westBoundLongitutude/gco:Decimal` (plus east longitude, and north & south latitude). If `west == east` AND `north == south`, the geometry is interpreted as a GeoJSON Point. Likewise, if `west == east` OR `north == south`, the geometry is interpreted as a GeoJSON LineString. In the future, a geographic element in the metadata that is NOT a bounding box could be used to more accurately depict the spatial bounding.

***

#### `isGlobal`
This field is calculated upon ingest of the `spatialBounding` and set to **true** if and only if the data is a bounding box from [-180, 180] longitude and [-90 to 90] latitude.

***

#### `acquisitionInstruments`
The top level path of this object is:
> /gmi:MI_Metadata/gmi:acquisitionInformation/gmi:MI_AcquisitionInformation//gmi:MI_Instrument

Sub-fields in the table below are relative to the above path. For fields listed twice, either path is accepted but the first path takes precedence.

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| instrumentIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gco:CharacterString)[1] |
| instrumentIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gmx:Anchor)[1] |
| instrumentType                    | (./gmi:type/gco:CharacterString)[1] |
| instrumentType                    | (./gmi:type/gmx:Anchor)[1] |
| instrumentDescription             | (./gmi:description/gco:CharacterString)[1] |

***

#### `acquisitionOperations`
The top level path of this object is:
> /gmi:MI_Metadata/gmi:acquisitionInformation/gmi:MI_AcquisitionInformation//gmi:MI_Operation

Sub-fields in the table below are relative to the above path. For fields listed twice, either path is accepted but the first path takes precedence.

| Sub-Field                        | XPath |
|----------------------------------|-------|
| operationIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gco:CharacterString)[1] |
| operationIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gmx:Anchor)[1] |
| operationType                    | (./gmi:type/gmi:MI_OperationTypeCode/@codeListValue)[1] |
| operationStatus                  | (./gmi:status/gmd:MD_ProgressCode/@codeListValue)[1] |
| operationDescription             | (./gmi:description/gco:CharacterString)[1] |

***

#### `acquisitionPlatforms`
The top level path of this object is:
> /gmi:MI_Metadata/gmi:acquisitionInformation/gmi:MI_AcquisitionInformation//gmi:MI_Platform

Sub-fields in the table below are relative to the above path. For fields listed twice, either path is accepted but the first path takes precedence.

| Sub-Field                       | XPath |
|---------------------------------|-------|
| platformIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gco:CharacterString)[1] |
| platformIdentifier              | (./gmi:identifier/gmd:MD_Identifier/gmd:code/gmx:Anchor)[1] |
| platformDescription             | (./gmi:description/gco:CharacterString)[1] |
| platformSponsor                 | ./gmi:sponsor/gmd:CI_ResponsibleParty/gmd:organisationName//gco:CharacterString |

***

#### `dataFormats`
The top level path of this object is:
> /gmi:MI_Metadata/gmd:distributionInfo/gmd:MD_Distribution//gmd:MD_Format

| Sub-Field                 | XPath |
|---------------------------|-------|
| name                      | (./gmd:name/gco:CharacterString)[1] |
| version                   | (./gmd:version/gco:CharacterString)[1] |

***

#### `links`
#### `contacts`
#### `creators`
#### `publishers`
#### `thumbnail`

***

#### `thumbnailDescription`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:graphicOverview/gmd:MD_BrowseGraphic/gmd:fileDescription/gco:CharacterString)[1]

***

#### `creationDate`
#### `revisionDate`
#### `publicationDate`
#### `citeAsStatements`
#### `crossReferences`
#### `largerWorks`
#### `useLimitation`
#### `legalConstraints`
#### `accessFeeStatement`
#### `orderingInstructions`

***

#### `edition`
> (/gmi:MI_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:edition/gco:CharacterString)[1]

***

#### DSMM Values
* {Accessibility, DataIntegrity, DataQualityAssessment, DataQualityAssurance, DataQualityControlMonitoring, Preservability, ProductionSustainability, TransparencyTraceability, Usability, Average}
#### `updateFrequency`
#### `presentationForm`
#### `services`







# Indexed ISO Metadata Fields
The table below represents the fields parsed by the OneStop Metadata API and placed into the Staging indices. 

| ES field                                    | XPath |
|---------------------------------------------|-------|
| keywords                         | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/descriptiveKeywords/MD_Keywords//keyword/ CharacterString` **OR** `Anchor`</sub> |
| *topicCategories*                | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/topicCategory//MD_TopicCategoryCode`</sub> |
| gcmdScience                      | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'science' (not case-sensitive)</sub> |
| gcmdLocations                    | <sub>Same path as keywords but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'location' or 'place' (not case-sensitive)</sub> |
| gcmdInstruments                  | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'instrument' (not case-sensitive)</sub> |
| gcmdPlatforms                    | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'platform' (not case-sensitive)</sub> |
| gcmdProjects                     | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'project' (not case-sensitive)</sub> |
| gcmdDataCenters                  | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'data center' (not case-sensitive)</sub> |
| gcmdDataResolution               | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'data resolution' (not case-sensitive)</sub> |
| **acquisitionInstruments** <sup>[details](#acquisition-instruments)</sup>       | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/instrument//MI_Instrument`</sub> |
| **acquisitionOperations** <sup>[details](#acquisition-operations)</sup>        | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/operation//MI_Operation`</sub> |
| **acquisitionPlatforms** <sup>[details](#acquisition-platforms)</sup>         | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/platform//MI_Platform`</sub> |
| dataFormats                      | <sub>`/MI_Metadata/distributionInfo/MD_Distribution//MD_Format/name/CharacterString`</sub> |
| **links** <sup>[details](#links)</sup>                        | <sub>`/MI_Metadata/distributionInfo/MD_Distribution//CI_OnlineResource`</sub> |
| **contacts** <sup>[details](#contacts)</sup>                     | <sub>`/MI_Metadata//CI_ResponsibleParty` |
| thumbnail                        | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/graphicOverview/MD_BrowseGraphic/fileName/ CharacterString`</sub> |
| *creationDate*                   | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/date/CI_Date/date/Date` where `./dateType/CI_DateTypeCode/[@codeListValue='creation']` in same `CI_Date` node</sub> |
| *revisionDate*                   | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/date/CI_Date/date/Date` where `./dateType/CI_DateTypeCode/[@codeListValue='revision']` in same `CI_Date` node</sub> |
| *publicationDate*                | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/date/CI_Date/date/Date` where `./dateType/CI_DateTypeCode/[@codeListValue='publication']` in same `CI_Date` node</sub> |
| dsmmAccessibility                | <sub>`/MI_Metadata/dataQualityInfo/DQ_DataQuality/report/DQ_ConceptualConsistency/ nameOfMeasure/CharacterString='Data Stewardship Maturity Assessment'/result/DQ_QuantitativeResult//Record` where stored value is numerical value of `./CodeListValue/@codeListValue` and measure is substring after last '#' of `./CodeListValue/@codeList`</sub> |
| dsmmDataIntegrity                | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmDataQualityAssessment        | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmDataQualityAssurance         | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmDataQualityControlMonitoring | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmPreservability               | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmProductionSustainability     | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmTransparencyTraceability     | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmUsability                    | <sub>*See XPath for dsmmAccessibility*</sub> |
| dsmmAverage                      | <sub>*Field calculated on ingest*</sub> |

--------------------------------------




### Spatial Bounding:
The coordinates of the EX_GeographicBoundingBox element, if found, are used to create a GeoJSON Polygon or GeoJSON Point. Global coordinates make isGlobal true. While we currently only search for a very specific geometry in the metadata (i.e., `EX_GeographicBoundingBox`), the field populated in Elasticsearch can support any GeoJSON object and thus we hope in the future to also include other shapes/lines/explicit points.


### Acquisition Instruments:
For each MI_AcquisitionInformation.instrument, 

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| instrumentIdentifier              | ./identifier/MD_Identifier/code/CharacterString |
| instrumentType                    | ./type/CharacterString |
| instrumentDescription             | ./description/CharacterString |


### Acquisition Operations:
For each MI_AcquisitionInformation.operation, 

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| operationDescription              | ./description/CharacterString |
| operationIdentifier               | ./identifier/MD_Identifier/code/CharacterString |
| operationStatus                   | ./status/MD_ProgressCode[@codeListValue] |
| operationType                     | ./type/MI_OperationTypeCode[@codeListValue] |


### Acquisition Platforms:
For each MI_AcquisitionInformation.platform, 

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| platformIdentifier                | ./identifier/MD_Identifier/code/CharacterString |
| platformDescription               | ./description/CharacterString |
| platformSponsor                   | ./sponsor/CI_ResponsibleParty/organisationName//CharacterString |


### Links:
For each MD_Distribution.CI_OnlineResource, 

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| linkName                          | ./name/CharacterString |
| linkProtocol                      | ./protocol/CharacterString |
| linkUrl                           | ./linkage/URL |
| linkDescription                   | ./description/CharacterString |
| linkFunction                      | ./function/CI_OnLineFunctionCode[@codeListValue] |


### Contacts:
For each CI_ResponsibleParty,

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| individualName                    | ./individualName/CharacterString **OR** ./individualName/Anchor |
| organizationName                  | ./organisationName/CharacterString **OR** ./organisationName/Anchor |
| role                              | ./role/CI_RoleCode[@codeListValue] |
***
