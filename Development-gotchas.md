### `set->freelist[fidx]` in `aset.c:AllocSetAlloc` contains a garbage pointer, resulting in a segfault.

This is usually the result of a memory leak. Verify that everything is being pfree'd properly.

#### HTAB entries inserted with a given key are not returned when retrieving with the same exact key.

Ensure that the first field of the entry struct you're using has the hash key as its **first** field. `dynhash.c` copies the key into the first `key_size` bytes of the struct it creates upon insertion, and will compare any following lookup keys to the first `key_size` bytes of any potential matching entries. If the hash key is not the first field, any assignments that are made to the first field will overwrite whatever `dynhash.c` copied into the field that it thought was the key, and thus no entries will be returned for the original insertion key.

#### After adding/changing library function names (such as in libpq), the linker starts throwing "undefined reference to" errors

Verify that the new function names are specified in the relevant exports.txt and exports.list files.

#### Generally nondeterministic bugs that only happen for certain inputs to the same query

Obviously, this could be anything, but often it's a `MemoryContext` issue. A `MemoryContext` may be getting deleted unexpectedly, causing `pfree` to ultimately get called on something that is still being accessed as if it's valid. This can obviously cause strange and unexpected behavior, so for these types of bugs this should be the first thing that is ruled out. 

#### `owner` is `NULL` in resowner.c:ResourceOwnerEnlargeRelationRefs, resulting in a segfault

This is usually the result of this function being called outside of a transaction.

#### `initdb` segfaults after changing the catalog schema

The catalog BKI file probably wasn't properly generated after changing the catalog. Try deleting `src/backend/catalog/postgres.bki`, and rebuilding. You should see the following output:

```
    Writing postgres.bki
    Writing schemapg.h
    Writing postgres.description
    Writing postgres.shdescription
```

Now, `make uninstall`, `make`, `make install` and run `initdb` again.

Also, if you added any indexes, verify that the order of the values of the `syscache.h:SysCacheIdentifier` enum maps correctly to the order of entries in `syscache.c:cacheinfo`. They should be perfectly parallel.

#### `relcache.c:RelationCacheInitializePhase3` segfaults after adding a system catalog to `syscache.c:cacheinfo`

`catversion.h:CATALOG_VERSION_NO` probably wasn't updated after a catalog change. If necessary, update it, rebuild (particularly `src/backend/catalog/postgres.bki`), reinstall, and run all necessary `initdb`s again.

### After running a utility statement, the expected changes aren't seen on all nodes. Inconsistent catalog data across nodes is a similar symptom. 

The statement likely needs to be executed on all target nodes. See `utility.c:ExecUtilityStmtOnNodes`.
