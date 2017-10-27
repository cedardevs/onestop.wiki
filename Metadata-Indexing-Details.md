# Indexed ISO Metadata Fields
The table below represents the fields parsed by the OneStop API and placed into the Staging index. 

*Italicized* ES fields may be removed in the future; **bold** ES fields are ones that are actually objects in which several sub-elements of the XPath node are stored (e.g., `contacts` is an object with fields `individualName`, `organizationName`, and `role`).

| ES field                                    | XPath |
|---------------------------------------------|-------|
| fileIdentifier                   | <sub>`/MI_Metadata/fileIdentifier/CharacterString`</sub> |
| parentIdentifier                 | <sub>`/MI_Metadata/parentIdentifier/Anchor` **OR** `CharacterString`</sub> |
| doi                              | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/identifier/MD_Identifier/code /Anchor` where `./authority/CI_Citation/title/CharacterString='Digital Object Identifier (DOI)'` in same `MD_Identifier` node</sub> |
| title                            | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/title/CharacterString`</sub> |
| alternateTitle                   | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/citation/CI_Citation/alternateTitle/CharacterString`</sub> |
| description                      | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/abstract/CharacterString`</sub> |
| keywords                         | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/descriptiveKeywords/MD_Keywords//keyword/ CharacterString` **OR** `Anchor`</sub> |
| *topicCategories*                | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/topicCategory//MD_TopicCategoryCode`</sub> |
| gcmdScience                      | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'science' (not case-sensitive)</sub> |
| gcmdLocations                    | <sub>Same path as keywords but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'location' or 'place' (not case-sensitive)</sub> |
| gcmdInstruments                  | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'instrument' (not case-sensitive)</sub> |
| gcmdPlatforms                    | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'platform' (not case-sensitive)</sub> |
| gcmdProjects                     | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'project' (not case-sensitive)</sub> |
| gcmdDataCenters                  | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'data center' (not case-sensitive)</sub> |
| gcmdDataResolution               | <sub>Same path as `keywords` but only when `./thesaurusName/CI_Citation/title/CharacterString` in same `keyword` node contains 'gcmd' and 'data resolution' (not case-sensitive)</sub> |
| **temporalBounding** <sup>[details](#temporal-bounding)</sup>             | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/ extent/EX_Extent[@id='boundingExtent']/temporalElement/EX_TemporalExtent/extent`</sub> |
| **spatialBounding** <sup>[details](#spatial-bounding)</sup>             | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/ extent/EX_Extent[@id='boundingExtent']/geographicElement/EX_GeographicBoundingBox`</sub> |
| isGlobal                         | <sub>*Field calculated on ingest*</sub> |
| **acquisitionInstruments** <sup>[details](#acquisition-instruments)</sup>       | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/instrument//MI_Instrument`</sub> |
| **acquisitionOperations** <sup>[details](#acquisition-operations)</sup>        | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/operation//MI_Operation`</sub> |
| **acquisitionPlatforms** <sup>[details](#acquisition-platforms)</sup>         | <sub>`/MI_Metadata/acquisitionInformation/MI_AcquisitionInformation/platform//MI_Platform`</sub> |
| dataFormats                      | <sub>`/MI_Metadata/distributionInfo/MD_Distribution//MD_Format/name/CharacterString`</sub> |
| **links** <sup>[details](#links)</sup>                        | <sub>`/MI_Metadata/distributionInfo/MD_Distribution//CI_OnlineResource`</sub> |
| **contacts** <sup>[details](#contacts)</sup>                     | <sub>`/MI_Metadata//CI_ResponsibleParty` |
| thumbnail                        | <sub>`/MI_Metadata/identificationInfo/MD_DataIdentification/graphicOverview/MD_BrowseGraphic/fileName/ CharacterString`</sub> |
| *modifiedDate*                   | <sub>`/MI_Metadata/dateStamp/Date` **OR** `/MI_Metadata/dateStamp/DateTime`</sub> |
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

### Temporal Bounding:
While these fields are all parsed, search with time filters uses beginDate and endDate only.

| Sub-Field                         | XPath |
|-----------------------------------|-------|
| beginDate                         | ./TimePeriod/beginPosition **OR** ./TimePeriod/begin/TimeInstant/timePosition |
| *beginIndeterminate*              | ./TimePeriod/beginPosition[@indeterminatePosition] **OR** ./TimePeriod/begin/TimeInstant/timePosition[@indeterminatePosition] |
| endDate                           | ./TimePeriod/endPosition **OR** ./TimePeriod/end/TimeInstant/timePosition |
| *endIndeterminate*                | ./TimePeriod/endPosition[@indeterminatePosition] **OR** ./TimePeriod/end/TimeInstant/timePosition[@indeterminatePosition] |
| *instant*                         | ./TimeInstant/timePosition |
| *instantIndeterminate*            | ./TimeInstant/timePosition[@indeterminatePosition] |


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