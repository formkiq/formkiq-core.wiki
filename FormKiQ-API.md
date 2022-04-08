## FormKiQ API

All endpoints require either Cognito / IAM Authentication unless the URL starts with /public. 

Public URLs are disabled by default and can be enabled through the CloudFormation installation.

### Documents

* [Get Document Listing](#Get-Document-Listing) : `GET /documents`
* [Create New Document](#Create-New-Document) : `POST /documents`
* [Get Document by Id](api/documents/get_documents_id.md) : `GET /documents/{documentId}`
* [Update Document](api/documents/patch_documents_id.md) : `PATCH /documents/{documentId}`
* [Delete Document](api/documents/delete_documents_id.md) : `DELETE /documents/{documentId}`
* [Get Versions of Document](api/documents/get_documents_versions.md) : `GET /documents/{documentId}/versions`
* [Get Content of Document](api/documents/get_documents_content.md) : `GET /documents/{documentId}/content`
* [Get Download URL for Id](api/documents/get_documents_download_url.md) : `GET /documents/{documentId}/url`
* [Get Upload URL](api/documents/get_documents_upload_url.md) : `GET /documents/upload`
* [Get Upload URL for ID](api/documents/get_documents_upload_url_id.md) : `GET /documents/{documentId}/upload`

### Document Tags
* [Get Tags of Document](api/documents/get_documents_tags.md) : `GET /documents/{documentId}/tags`
* [Add Tag(s) to Document](api/documents/get_documents_tags.md) : `POST /documents/{documentId}/tags`
* [Get Document Tag by Key](api/documents/get_documents_tag.md) : `GET /documents/{documentId}/tags/{tagKey}`
* [Replace Document Tag Value](api/documents/put_documents_tag.md) : `PUT /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag](api/documents/delete_documents_tag.md) : `DELETE /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag Value](api/documents/delete_documents_tag_value.md) : `DELETE /documents/{documentId}/tags/{tagKey}/{tagValue}`

### Documents Search

* [Search for Documents](api/documents/post_search_documents.md) : `POST /search`

### Miscellaneous Endpoints

* [Version](api/misc/get_version.md) : `GET /version`
* [Sites](api/misc/get_sites.md) : `GET /sites`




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

Creates a new Document.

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

**Data example**

```json
{
    "username": "iloveauth@example.com",
    "password": "abcd1234"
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
