* Funnel analysis is huge
  * Streaming joins
* Use Bloom filters for streaming joins to determine when we need to look on disk for rows to join on
* Get email addresses from beta users so we can send them information about progress and availability
* Efficient set operations on large sets should be an integral feature (e.g. for split testing, uniques, targeting, etc.)
  * It would be awesome if we could use SQL's set operations for this
  * Have a `SETELEMENT` column type for use with `UNION`, `INTERSECT`, etc.