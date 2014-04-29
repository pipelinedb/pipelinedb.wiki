1. Create a header file in `src/backend/catalog`. This file assigns an OID to the table and describes the table's schema. There are plenty of other catalog headers in this directory to use as a starting point.
2. Add the header file to `src/backend/catalog/Makefile`. This is very important, as the `genbki` script won't see the header unless it's in the Makefile.
3. Declare any indexes on the catalog table in `src/include/catalog/indexing.h`.
4. Once the schema is finalized, change `CATALOG_VERSION_NO` in `src/include/catalog/catversion.h` to reflect the current version of the schema.
4. Rebuild, install and run `initdb` and `initgtm` commands.