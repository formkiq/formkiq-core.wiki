## FormKiQ API

All endpoints require either Cognito / IAM Authentication unless the URL starts with /public. 

Public URLs are disabled by default and can be enabled through the CloudFormation installation.

### Documents

* [Get Document Listing](#Get-Document-Listing) : `GET /documents`
* [Create New Document](#Create-New-Document) : `POST /documents`
* [Get Document by Id](#Get-Document-by-Id) : `GET /documents/{documentId}`
* [Update Document](#Update-Document) : `PATCH /documents/{documentId}`
* [Delete Document](#Delete-Document) : `DELETE /documents/{documentId}`
* [Get Document Versions](#Get-Document-Versions) : `GET /documents/{documentId}/versions`
* [Get Document Content](#Get-Document-Content) : `GET /documents/{documentId}/content`
* [Get Document Download URL](#Get-Document-Download-Url) : `GET /documents/{documentId}/url`
* [Get Document Upload URL](#Get-Document-Upload-Url) : `GET /documents/upload`
* [Get Document Upload URL for ID](#Get-DocumentId-Upload-Url) : `GET /documents/{documentId}/upload`

### Document Tags
* [Get Tags For Document](#Get-Tags-For-Document) : `GET /documents/{documentId}/tags`
* [Add Tag(s) to Document](#Add-Tags-to-Document) : `POST /documents/{documentId}/tags`
* [Get Document Tag by Key](#Get-Document-Tag-By-Key) : `GET /documents/{documentId}/tags/{tagKey}`
* [Update Document Tag Value](#Update-Document-Tag-Value) : `PUT /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag](#Delete-Document-Tag) : `DELETE /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag Value](#Delete-Document-Tag-Value) : `DELETE /documents/{documentId}/tags/{tagKey}/{tagValue}`

### Documents Search

* [Search for Documents](#Search-For-Documents) : `POST /search`

### Miscellaneous Endpoints

* [Version](#Get-Version) : `GET /version`
* [Sites](#Get-Sites) : `GET /sites`




## API Details

### Get Document Listing
Returns a list of documents order by inserted date desc.

**URL** : `/documents`

**Method** : `GET`

**Auth required** : YES

**Parameters**
|Parameter|Description|
|--------------|--------------------------|
| date | The inserted date of documents to return (yyyy-MM-dd) |
| tz | The timezone the date parameter is in (-0600) |
| next | Token to get the next set of documents |
| previous | Token to get the previous set of documents |
| siteId | Site Identifer |
| limit | The number of documents to return |

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "next": "string",
  "previous": "string",
  "documents": [
    {
      "siteId": "string",
      "path": "string",
      "insertedDate": "2022-04-08T21:48:43.494Z",
      "checksum": "string",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contentType": "string",
      "userId": "string",
      "contentLength": 0,
      "versionId": "string"
    }
  ]
}
```

### Create New Document

Saves a new document.

**URL** : `/documents`

**Method** : `POST`

**Auth required** : YES

**Parameters**
|Parameter|Description|
|--------------|--------------------------|
| siteId | Site Identifer |

**Data constraints**

```json
{
  "path": "string",
  "contentType": "string",
  "isBase64": true,
  "content": "string",
  "tags": [
    {
      "key": "string",
      "value": "string"
    }
  ],
  "documents": [
    {
      "path": "string",
      "contentType": "string",
      "isBase64": true,
      "content": "string",
      "tags": [
        {
          "key": "string",
          "value": "string"
        }
      ]
    }
  ]
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "siteId": "string",
  "uploadUrl": "string",
  "documents": [
    {
      "documentId": "string",
      "uploadUrl": "string"
    }
  ]
}
```
