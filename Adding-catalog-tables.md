1. Create a header file in `src/backend/catalog`. This file assigns an OID to the table and describes the table's schema. There are plenty of other catalog headers in this directory to use as a starting point.
2. Add the header file to `POSTGRES_BKI_SRCS` in `src/backend/catalog/Makefile`. This is very important, as the `genbki` script won't see the header unless it's in the Makefile. If any source files are associated with the catalog table, add the associated object file to `OBJS` in `src/backend/catalog/Makefile`.
3. Declare any indexes on the catalog table in `src/include/catalog/indexing.h`.
4. Once the schema is finalized, change `CATALOG_VERSION_NO` in `src/include/catalog/catversion.h` to reflect the current version of the schema.
4. `make clean; make; make install; make bootstrap`.
5. Make sure to update `CATALOG_VERSION_NO` (in `src/include/catalog/catversion.h`) whenever you add or update a catalog table.