**when calling `heap_open`, `owner` is `NULL` in resowner.c:ResourceOwnerEnlargeRelationRefs, resulting in a segfault**

This is usually a result of calling `heap_open` outside of a transaction.