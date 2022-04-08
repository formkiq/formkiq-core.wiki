## FormKiQ API

All endpoints require either Cognito / IAM Authentication unless the URL starts with /public. 

Public URLs are disabled by default and can be enabled through the CloudFormation installation.

### Documents

* [Get Document Listing](api/documents/get_documents.md) : `GET /documents`
* [Create New Document](api/documents/post_documents.md) : `POST /documents`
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