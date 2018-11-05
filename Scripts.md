# Scripts
Various scripts to help with maintenance and batch tasks in the DSpace PostgreSQL database.

- [migrate-fields.sh](https://gist.github.com/alanorth/714da46138e6c619eec49d15a65a9413) — Migrate metadata fields from one to another
- [move-collections.sh](https://gist.github.com/alanorth/e60b530ed4989df0c731afbb0c640515) — Move collections from one community to another
- [generate-thumbnails.py](https://gist.github.com/alanorth/2206f24483fe5f0454fc) — Download PDFs from a CSV file and create thumbnails for use with SAFBuilder
- [fix-metadata-values.py](https://gist.github.com/alanorth/df92cbfb54d762ba21b28f7cd83b6897) — Find and replace metadata values in the PostgreSQL database (from CSV)
- [delete-metadata-values.py](https://gist.github.com/alanorth/bd7d58c947f686401a2b1fadc78736be) — Delete values in the PostgreSQL database (from a column in a CSV)
- [rest-find-collections.py](https://gist.github.com/alanorth/ddd7f555f0e487fe0e9d3eb4ff26ce50) — Quickly find all collections under a given community using the DSpace REST API
- [resolve-orcids.py](https://gist.github.com/alanorth/57a88379126d844563c1410bd7b8d12b) — Query the public ORCID API for names associated with ORCID identifiers, optionally from a DSpace authority Solr core.
- [orcid-authority-to-item.py](https://gist.github.com/alanorth/24d8081a5dc25e2a4e27e548e7e2389c) — Map ORCID identifiers from DSpace's Solr authority core to PostgreSQL by creating new cg.creator.id fields in each matching item.
- [add-orcid-identifiers-csv.py](https://gist.github.com/alanorth/a49d85cd9c5dea89cddbe809813a7050) — Add ORCID identifiers to items for a given author name from CSV.
- [add-dc-rights.py](https://gist.github.com/alanorth/4ff81d5f65613814a66cb6f84fdf1fc5) — Add usage rights (dc.rights) to items from CSV. 