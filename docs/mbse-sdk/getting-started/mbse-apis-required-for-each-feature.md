---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---

### List of APIs required for implementing the features

>**Note**: The mandatory APIs are required to integrate any system through SDK.

| Feature            | APIs to be Implemented                                                                                                                                                                                                                                         |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Basic Element Sync | **Element APIs:**<br>* Get<br>* Add<br>* Update<br>* Query                                                                                                                                                                                                     |
| Relation           | **Relation APIs:**<br>* Create <br>* Delete<br><br>Element Get API should also provide relations<br><br>**Element Type Get API:**<br>* Provide metadata for relations                                                                                          |
| Revisions          | **Multi Element Revision APIs:**<br>* Get revisions<br>* Get elements changed in revision <br> * Get elements at revision <br><br>**Element Type Get API:**<br>* Provide metadata for history                                                                  |
| Comments           | **Comment APIs:**<br>* Get Comments<br>* Add Comment<br><br>Element Get, Query Elements, and Get Elements At Revision APIs should provide `commentIds` when `expand` includes `COMMENTS`<br><br>**Element Type Get API:**<br>* Provide metadata for `comments` |
| Files              | **File APIs:**<br>* Get File<br>* Add File<br>* Delete File (if supported by the end system)<br><br>Element Get, Query Elements, and Get Elements At Revision APIs should provide `files` when `expand` includes `FILES`<br><br>**Element Type Get API:**<br>* Provide metadata for `files`<br>* Provide `inlineFileUrlPrefix` to synchronize inline images of rich text |
| Element References (Mentions) | **Element Type Get API:**<br>* Provide metadata for `elementReference`<br>* Provide `elementReferenceSupported` in `comments`, if supported in comments<br><br>**Properties and Stereotypes Get APIs:**<br>* Provide `isElementReferenceSupported` for the properties and tags which support references |
