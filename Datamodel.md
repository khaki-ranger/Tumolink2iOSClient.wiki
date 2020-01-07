### users

| 名前 | 型 | 備考 |
----|----|----
|id |String |  |
|email |String |  |
|username |String |  |
|imageUrl |String |  |
|hasSetupAccount |Boolean |  |
|isActive |Boolean |  |
|timeStamp |TimeStamp |  |

### spots

| 名前 | 型 | 備考 |
----|----|----
|id |String |  |
|name |String |  |
|owner |String |  |
|geopoint |Geopoint |  |
|description |String |  |
|address |String |  |
|isPublic |Boolean |  |
|images |Array  |  |
|isActive |Boolean |  |
|timeStamp |TimeStamp |  |

### tumoli

| 名前 | 型 | 備考 |
----|----|----
|id |String |  |
|userId |String |  |
|spotId |String |  |
|possibility |Int |  |
|date |TimeStamp |  |
|startTime |TimeStamp |  |
|endTime |TimeStamp |  |
|images |Array  |  |
|isActive |Boolean |  |
|timeStamp |TimeStamp |  |

### spotuser

| 名前 | 型 | 備考 |
----|----|----
|id |String |  |
|userId |String |  |
|spotId |String |  |
|isApproved |Boolean |  |
|isActive |Boolean |  |
|timeStamp |TimeStamp |  |

### informations

| 名前 | 型 | 備考 |
----|----|----
|id |String |  |
|type |String |  |
|from |String |  |
|isRead |Boolean |  |
|isActive |Boolean |  |
|timeStamp |TimeStamp |  |