# FormKiQ API

All endpoints require either Cognito / IAM Authentication unless the URL starts with /public. 

Public URLs are disabled by default and can be enabled through the CloudFormation installation.

## Documents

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

## Document Tags
* [Get Tags For Document](#Get-Tags-For-Document) : `GET /documents/{documentId}/tags`
* [Add Tag(s) to Document](#Add-Tags-to-Document) : `POST /documents/{documentId}/tags`
* [Get Document Tag by Key](#Get-Document-Tag-By-Key) : `GET /documents/{documentId}/tags/{tagKey}`
* [Update Document Tag Value](#Update-Document-Tag-Value) : `PUT /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag](#Delete-Document-Tag) : `DELETE /documents/{documentId}/tags/{tagKey}`
* [Delete Document Tag Value](#Delete-Document-Tag-Value) : `DELETE /documents/{documentId}/tags/{tagKey}/{tagValue}`

## Documents Search

* [Search for Documents](#Search-For-Documents) : `POST /search`

## Miscellaneous Endpoints

* [Version](#Get-Version) : `GET /version`
* [Sites](#Get-Sites) : `GET /sites`




# API Details

## Get Document Listing
Returns a list of documents order by inserted date desc

**URL** : `/documents`

**Method** : `GET`

**Auth required** : `YES`

**Parameters**
|Parameter|Description|
|--------------|--------------------------|
| date | The inserted date of documents to return (yyyy-MM-dd) |
| tz | The timezone the date parameter is in (-0600) |
| next | Token to get the next set of documents |
| previous | Token to get the previous set of documents |
| siteId | Site Identifer |
| limit | The number of documents to return |

### Success Response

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

## Create New Document

Saves a new document

**URL** : `/documents`

**Method** : `POST`

**Auth required** : `YES`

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

### Success Response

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

## Get Document by Id

Retrieves a document details

**URL** : `/documents/{documentId}`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [required]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]

### Return type

[**DocumentItem**](#DocumentItem)

## Update Document

Update a document details

**URL** : `/documents/{documentId}`

**Method** : `PATCH`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]

### Request Body

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **DocumentBody** | [**DocumentBody**](#DocumentBody)| Document object |

### Return type

[**DocumentPostResponse**](#DocumentPostResponse)

## Delete Document

Delete a document

**URL** : `/documents/{documentId}`

**Method** : `DELETE`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]

### Return type

(empty response body)

## Get Document Versions

Get a listing of document content versions

**URL** : `/documents/{documentId}/versions`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]
 **next** | **String**| Next Page Token. | [optional] [default to null]

### Return type

[**DocumentItemsVersions**](#DocumentItemsVersions)

### Get Document Content

Get a document's contents

**URL** : `/documents/{documentId}/content`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]
 **versionId** | **String**| Version Identifier | [optional] [default to null]

### Return type

[**DocumentContent**](#DocumentContent)

## Get Document Download URL

Returns a url for the document's contents that expires (default 48 hours)

**URL** : `/documents/{documentId}/url`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **duration** | **Integer**| Indicates the number of hours request is valid for. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]
 **versionId** | **String**| Version Identifier | [optional] [default to null]

### Return type

[**DocumentUrl**](#DocumentUrl)

## Get Document Upload URL

Returns a url that can be used to upload a document that is larger than 5 MB

**URL** : `/documents/upload`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **duration** | **Integer**| Indicates the number of hours request is valid for. | [default to null]
 **path** | **String**| The upload file&#39;s path. | [optional] [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]
 **contentLength** | **Integer**| Indicates the size of the entity-body. | [optional] [default to null]

### Return type

[**DocumentUrl**](#DocumentUrl)

## Get Document Upload URL for ID

Returns a url that can be used to upload documents larger than 5 MB for a specific documentId

**URL** : `/documents/{documentId}/upload`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier. | [default to null]
 **duration** | **Integer**| Indicates the number of hours request is valid for. | [default to null]
 **siteId** | **String**| Site Identifier. | [optional] [default to null]
 **contentLength** | **Integer**| Indicates the size of the entity-body. | [optional] [default to null]

### Return type

[**DocumentUrl**](#DocumentUrl)

## Get Tags For Document

Get a listing of a document's tags

**URL** : `/documents/{documentId}/tags`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]
 **limit** | **String**| Limit Results | [optional] [default to null]
 **next** | **String**| Next page of results token | [optional] [default to null]
 **previous** | **String**| Previous page of results token | [optional] [default to null]

### Return type

[**DocumentItemsTags**](#DocumentItemsTags)

## Add Tags to Document

Add tag(s) to a document

**URL** : `/documents/{documentId}/tags`

**Method** : `POST`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]

### Request Body

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **DocumentItemTag** | [**DocumentItemTag**](#DocumentItemTag)| Request body to add a single tag |
 **DocumentTagsPost** | [**DocumentTagsPost**](#DocumentTagsPost)| Request body to add multiple tags |

### Return type

(empty response body)

## Get Document Tag by Key

Get a document's tag by key

**URL** : `/documents/{documentId}/tags/{tagKey}`

**Method** : `GET`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **tagKey** | **String**| Tag Key | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]

### Return type

[**DocumentItemTag**](#DocumentItemTag)

## Update Document Tag Value

Update the value(s) of a document's tag

**URL** : `/documents/{documentId}/tags/{tagKey}`

**Method** : `PUT`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **tagKey** | **String**| Tag Key | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]

### Request Body

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **DocumentItemTagValueBody** | [**DocumentItemTagValueBody**](#DocumentItemTagValueBody)| Request body to update tag |

### Return type

(empty response body)

## Delete Document Tag

Delete a document's tag

**URL** : `/documents/{documentId}/tags/{tagKey}`

**Method** : `DELETE`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **tagKey** | **String**| Tag Key | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]

### Return type

(empty response body)

## Delete Document Tag Value

Delete a document's valid tag/value combination

**URL** : `/documents/{documentId}/tags/{tagKey}/{tagValue}`

**Method** : `DELETE`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **documentId** | **String**| Document Identifier | [default to null]
 **tagKey** | **String**| Tag Key | [default to null]
 **tagValue** | **String**| Tag Key Value | [default to null]
 **siteId** | **String**| Site Identifier | [optional] [default to null]

### Return type

(empty response body)


## Search for Documents

Document search query request

**URL** : `/search`

**Method** : `POST`

**Auth required** : `YES`

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **siteId** | **String**| Site Identifier | [optional] [default to null]
 **limit** | **String**| Limit Results | [optional] [default to null]
 **next** | **String**| Next page of results token | [optional] [default to null]
 **previous** | **String**| Previous page of results token | [optional] [default to null]

### Request Body

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **DocumentSearchBody** | [**DocumentSearchBody**](#DocumentSearchBody)| Document search request |

### Return type

[**DocumentSearchResults**](#DocumentSearchResults)


## Version

Return the version of FormKiQ

**URL** : `/version`

**Method** : `GET`

**Auth required** : `YES`

### Parameters
This endpoint does not need any parameter.

### Return type

[**Version**](#Version)

## Sites

Returns the list of sites the user has access to

**URL** : `/sites`

**Method** : `GET`

**Auth required** : `YES`

### Parameters
This endpoint does not need any parameter.

### Return type

[**Sites**](#Sites)


# Models

## DocumentBody_documents

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **String** | Path or Name of document | [optional] [default to null]
**contentType** | **String** | Document Content-Type | [optional] [default to null]
**isBase64** | **Boolean** | Is Content Base64 encoded | [optional] [default to null]
**content** | **String** | Document content | [optional] [default to null]
**tags** | [**List**](#WebhookBody_tags) | List of tags | [optional] [default to null]

## DocumentBody

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **String** | Path or Name of document | [optional] [default to null]
**contentType** | **String** | Document Content-Type | [optional] [default to null]
**isBase64** | **Boolean** | Is Content Base64 encoded | [optional] [default to null]
**content** | **String** | Document content | [default to null]
**tags** | [**List**](#WebhookBody_tags) | List of tags | [optional] [default to null]
**documents** | [**List**](#DocumentBody_documents) | List of related documents | [optional] [default to null]

## DocumentContent

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **String** | Document content | [optional] [default to null]
**contentUrl** | **String** | Url to document content | [optional] [default to null]
**contentType** | **String** | Document Content-Type | [optional] [default to null]
**isBase64** | **Boolean** | Is Content Base64 encoded | [optional] [default to null]

## DocumentId

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentId** | **UUID** | Document Identifier | [default to null]
**siteId** | **String** | Site Identifier | [optional] [default to null]

## DocumentItem_documents

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **String** | Path or Name of document | [optional] [default to null]
**insertedDate** | **Date** | Inserted Timestamp | [optional] [default to null]
**checksum** | **String** | Document checksum, changes when document file changes | [optional] [default to null]
**documentId** | **UUID** | Document Identifier | [optional] [default to null]
**contentType** | **String** | Document Content-Type | [optional] [default to null]
**userId** | **String** | User who added document | [optional] [default to null]
**contentLength** | **Integer** | Document size | [optional] [default to null]
**versionId** | **String** | Document version | [optional] [default to null]
**belongsToDocumentId** | **String** | Parent Document Identifier | [optional] [default to null]

## DocumentItem

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**previous** | **String** | Previous page of results token | [optional] [default to null]
**siteId** | **String** | Site Identifier | [optional] [default to null]
**path** | **String** | Path or Name of document | [default to null]
**insertedDate** | **Date** | Inserted Timestamp | [optional] [default to null]
**checksum** | **String** | Document checksum, changes when document file changes | [optional] [default to null]
**documentId** | **UUID** | Document Identifier | [default to null]
**contentType** | **String** | Document Content-Type | [optional] [default to null]
**userId** | **String** | User who added document | [optional] [default to null]
**contentLength** | **Integer** | Document size | [optional] [default to null]
**versionId** | **String** | Document version | [optional] [default to null]
**belongsToDocumentId** | **String** | Parent Document Identifier | [optional] [default to null]
**documents** | [**List**](#DocumentItem_documents) | List of related documents | [optional] [default to null]

## DocumentItemsResults

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**previous** | **String** | Previous page of results token | [optional] [default to null]
**documents** | **List** | List of documents | [optional] [default to null]

## DocumentItemsTags

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**previous** | **String** | Previous page of results token | [optional] [default to null]
**tags** | [**List**](#DocumentItemTag) | List of tags | [optional] [default to null]

## DocumentItemsVersions

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**versions** | [**List**](#DocumentItemVersion) | List of document versions | [optional] [default to null]

## DocumentItemTag

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**insertedDate** | **String** | Inserted Timestamp | [optional] [default to null]
**documentId** | **String** | Document Identifier | [optional] [default to null]
**type** | **String** | Tag type | [optional] [default to null]
**userId** | **String** | User who added document | [optional] [default to null]
**value** | **String** | Tag value | [default to null]
**values** | **List** | Tag values | [optional] [default to null]
**key** | **String** | Tag key | [default to null]

## DocumentItemTagValueBody

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **String** | Tag value | [optional] [default to null]
**values** | **List** | Tag values | [optional] [default to null]

## DocumentItemVersion

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**versionId** | **String** | Document version | [default to null]
**lastModifiedDate** | **String** | Last modified date | [optional] [default to null]

## DocumentPostResponse_documents

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentId** | **String** | Document Identifier | [optional] [default to null]
**uploadUrl** | **String** | Url to upload document to | [optional] [default to null]

## DocumentPostResponse

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentId** | **UUID** | Document Identifier | [optional] [default to null]
**siteId** | **String** | Site Identifier | [optional] [default to null]
**uploadUrl** | **String** | Url to upload document to | [optional] [default to null]
**documents** | [**List**](#DocumentPostResponse_documents) | List of related documents | [optional] [default to null]

## DocumentSearchBody

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | [**DocumentSearchTag**](#DocumentSearchTag) |  | [default to null]

## DocumentSearchItemTag

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**beginsWith** | **String** | Searches for strings that begin with | [optional] [default to null]
**eq** | **String** | Searches for strings that eq | [optional] [default to null]
**key** | **String** | Tag key to search | [default to null]

## DocumentSearchMatchTag

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | Tag key | [optional] [default to null]
**value** | **String** | Tag value | [optional] [default to null]
**type** | **String** | Tag type | [optional] [default to null]

## DocumentSearchResults

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**previous** | **String** | Previous page of results token | [optional] [default to null]
**documents** | **List** | List of search result documents | [optional] [default to null]

## DocumentSearchTag

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tag** | [**DocumentSearchItemTag**](#DocumentSearchItemTag) |  | [default to null]
**documentIds** | **List** | List of DocumentIds to filter search results on | [optional] [default to null]

## DocumentTagsPost

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | [**List**](#DocumentItemTag) | List of tags | [default to null]

## DocumentUrl

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**documentId** | **String** | Document Identifier | [optional] [default to null]
**url** | **String** | Document content url | [optional] [default to null]

## Site

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**siteId** | **String** | Site Identifier | [optional] [default to null]
**uploadEmail** | **String** | SiteId document upload email address | [optional] [default to null]

## Sites

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sites** | [**List**](#Site) |  | [optional] [default to null]

## Version

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **String** | FormKiQ version | [optional] [default to null]
**type** | **String** | FormKiQ type | [optional] [default to null]

## Webhook

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**siteId** | **String** | Site Identifier | [optional] [default to null]
**name** | **String** | Webhook name | [optional] [default to null]
**url** | **String** | Webhook url | [optional] [default to null]
**insertedDate** | **Date** | Inserted Timestamp | [optional] [default to null]
**id** | **UUID** | Webhook Identifier | [optional] [default to null]
**userId** | **String** | User who added document | [optional] [default to null]

## WebhookBody_tags

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | Tag key | [optional] [default to null]
**value** | **String** | Tag value | [optional] [default to null]

## WebhookBody

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name of webhook | [default to null]
**ttl** | **String** | Webhook time to live (expiry) | [optional] [default to null]
**enabled** | **String** | Is webhook enabled | [optional] [default to null]
**tags** | [**List**](#WebhookBody_tags) | List of tags | [optional] [default to null]

## WebhookPostResponse

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | [optional] [default to null]
**siteId** | **String** | Site Identifier | [optional] [default to null]

## WebhookResults

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**webhooks** | [**List**](#Webhook) |  | [optional] [default to null]

## WebhookTag

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**insertedDate** | **String** | Inserted Timestamp | [optional] [default to null]
**webhookId** | **String** | Webhook Identifier | [optional] [default to null]
**type** | **String** | Tag type | [optional] [default to null]
**userId** | **String** | User who added document | [optional] [default to null]
**value** | **String** | Tag value | [default to null]
**key** | **String** | Tag key | [default to null]

## WebhookTags

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **String** | Next page of results token | [optional] [default to null]
**previous** | **String** | Previous page of results token | [optional] [default to null]
**tags** | [**List**](#WebhookTag) |  | [optional] [default to null]