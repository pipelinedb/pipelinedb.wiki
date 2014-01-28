#### When calling `heap_open`, `owner` is `NULL` in resowner.c:ResourceOwnerEnlargeRelationRefs, resulting in a segfault

This is usually a result of calling `heap_open` outside of a transaction.

#### initdb` segfaults after changing the catalog schema

The catalog BKI file probably wasn't properly generated after changing the catalog. Try deleting `src/backend/catalog/postgres.bki`, and rebuilding. You should see the following output:

```
    Writing postgres.bki
    Writing schemapg.h
    Writing postgres.description
    Writing postgres.shdescription```
```

Now, reinstall and run `initdb` again.

#### `relcache.c:RelationCacheInitializePhase3` segfaults after adding a system catalog to `syscache.c:cacheinfo`

`catversion.h:CATALOG_VERSION_NO` probably wasn't updated after a catalog change. If necessary, update it, rebuild (particularly `src/backend/catalog/postgres.bki`), reinstall, and run all necessary `initdb`s again.

### After running a utility statement, the expected changes aren't seen on all nodes. Inconsistent catalog data across nodes is a similar symptom. 

The statement likely needs to be executed on all target nodes. See `utility.c:ExecUtilityStmtOnNodes`.
