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

**Move metadata fields from one to another**:

```
# update metadatavalue set metadata_field_id=109 where metadata_field_id=66;
```

Where `109` is the ID of the new field, and `66` is the ID of the old field. IDs come from the `metadatafieldregistry` (see above). Make sure to do a full Discovery reindex afterwards (`index-discovery -bf`).

**Delete blank metadata values**:

```
# delete from metadatavalue where resource_type_id=2 and text_value='';
DELETE 226
```

Requires a full Discovery reindex afterwards (`index-discovery -bf`).