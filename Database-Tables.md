## threads

Used for storing which user opened which thread. This is needed for `/archive`.

|Column|Attributes|Description|
|-|-|-|
|channel_id|BIGINT NOT NULL|The id of the thread channel.|
|author_id|BIGINT NOT NULL|The id of the user who started the thread.|
|category_id|BIGINT NOT NULL|The id of the category in which the thread was initially created.|