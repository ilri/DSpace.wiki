# PostgreSQL queries

**Find metadata_field_id for known text_value:**

```
# select * from metadatavalue where text_value='2015-03-09T17:51:03Z';
```

**item_id to handle**:

```
# select handle from item, handle where handle.resource_id = item.item_id AND item.item_id = '22563';
```

## List of metadata_field_id

- 11:  dc.date.accessioned
- 12:
- 15: dc.date.issued