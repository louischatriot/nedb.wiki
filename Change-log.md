The change log only begins at v0.7.14, I didn't feel the need to make one before.



#### v0.7.14
* CRUD functionality
* Following operators for querying: $lt, $lte, $gt, $gte, $in, $nin, $ne, $exists, $or, $and, $not
* As with Mongo, you can if a document's field is an array, matching the document means matching any element of the array
* Modifiers to update documents: $set, $inc, and array modifiers ($push, $pop, $addToSet, $each)
* Indexing (works with exact matching, comparison operators and $in)