## Archtecture

```mermaid
graph LR

User((User))
IDProvider

subgraph uploader
ConsoleDistribution[["ConsoleDistribution
(CloudFront)"]]
ConsoleBucket[("ConsoleBucket
(S3)")]
Api[["Api
(ApiGatewayV2)"]]
UserFunction["UserFunction
(Lambda)"]
FileFunction["FileFunction
(Lambda)"]
AuthClient["AuthClient
(Cognito)"]
FileTable[("FileTable
(DynamoDB)")]
UserTable[("UserTable
(DynamoDB)")]
FileBucket[("FileBucket
(S3)")]
end

User --->|"read/post/update/delete"| ConsoleDistribution ---> ConsoleBucket
ConsoleDistribution --->|/v1| Api
Api --->|/v1/user| UserFunction ---> UserTable
Api --->|/v1/file| FileFunction ---> FileTable
FileFunction ---> FileBucket
Api -.-> AuthClient ---> IDProvider
```

## Table: User
### Schema
|AttrName|Type|Key  |
|--------|----|-----|
|Id      |S   |Hash |
|Attr    |S   |Range|
|Name    |S   |     |

### Attributes
* **Id**: User ID
* **Attr**: Always `Main`
* **Name**: Unique user name to be used in URL path

### Index: NameIndex
|AttrName|Key  |
|--------|-----|
|Name    |Hash |

## Table: File
### Schema
|AttrName|Type|Key  |
|--------|----|-----|
|Key     |S   |Hash |
|Attr    |S   |Range|
|UserId  |S   |     |
|Name    |S   |     |
|CType   |S   |     |
|TS      |N   |     |
|Size    |N   |     |
|W       |N   |     |
|H       |N   |     |
|Status  |S   |     |
|UserIdx |S   |     |

### Attributes
* **Key**: S3 object key. Not reused. randomized string.
* **Attr**: Attributes of this object
  * **Orig**: Original file
  * **Rep:{W}x{H}**: Reduced replica
* **UserId**: User ID by IDP
* **UserIdx**: Same as `UserId` when `Attr` is `Orig`. Otherwise, empty.
* **Name**: Filename
* **CType**: Content Type
* **TS**: Created at
* **Size**: Image size(bytes)
* **W**,**H**: Widht and height
* **Status**: reserved|available|deleting|deleted

### Index: UserIndex
|AttrName|Key  |
|--------|-----|
|UserIdx |Hash |
|TS      |Range|