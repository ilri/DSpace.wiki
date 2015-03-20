# Maintenance tasks
A cheat sheet for DSpace maintenance tasks. DSpace administration is tricky so this should serve as a notebook for myself as well as a resource for others to learn from me.

## Moving communities
In DSpace you move communities by changing the relationship it has with its parent. There is a tool for moving collections but it requires using the `dspace` command line utility.

## Moving collections
Unlike communities, there is no tool for moving collections. An easy method to move a collection to a new community, however, is:

- Create the collection in the new community
- Export the metadata (CSV) of the old collection
- Edit the `collection` column to reflect the new collection
- Re-import
- Delete the old collection

After this you need to make sure to re-create the collection's authorizations!

### Moving many collections
Moving many collections is more tricky, and requires raw SQL commands and full re-indexing.