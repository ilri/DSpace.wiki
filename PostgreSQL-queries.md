# PostgreSQL queries

**Find metadata_field_id for known text_value:**

```
# select * from metadatavalue where text_value='2015-03-09T17:51:03Z';
```

**item_id or resource_id to handle**:

```
# select handle from item, handle where handle.resource_id = item.item_id AND item.item_id = '22563';
```

**List all metadata fields and their IDs**:

```
# select * from metadatafieldregistry;
```