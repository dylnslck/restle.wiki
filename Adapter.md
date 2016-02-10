# Adapter

Adapters are the interface between a Restle app and a persistence layer. The Adapter interface is a strict one that provides the methods necessary for creating, reading, updating, and deleting database records. An adapter's responsibility is to send sideloaded json back to Restle; an example is below.

```js
// stored in persistence layer
{
  id: 1,
  name: 'Jimmy John',
  pets: [ 1, 2 ],
  company: 4
}

// the adapter needs to return
{
  id: 1,
  name: 'Jimmy John',
  pets: [{
    id: 1,
    name: 'Spot'
  }, {
    id: 2,
    name: 'Lucy'
  }],
  company: { id: 5, industry: 'electronics' }
}
```

Restle provides an appropriate model instance for each adapter method, which includes all attribute and relationship information necessary for properly sideloading records.

## API

### Adapter(options)

### .connect() -> Boolean `async`

Connect to the persistence layer.

### .disconnect() -> Boolean `async`

Disconnect from the persistence layer.

### .retrieve(model, ids) -> (Object|Object[]) `async`

This method retrieves pure records from the persistence layer with matching ids as 'ids', or all records if `ids` is undefined.

### .find(model, options) -> Object[] `async`

Retrieves many records from the persistence layer. The method must perform necessary pagination, filtering, inclusion, and sparse fieldsets as defined by the JSON API spec (www.jsonapi.org). This method must return an array of sideloaded JSON records, and the array must have a 'count' property indicating the total number of records before pagination.

### .findRecord(model, id) -> Object `async`

This method retrieves a single record from the persistence layer.

### .create(model, data) -> Object `async`

This method creates a record on the persistence layer. This method's responsibility is to add the record then return the sideloaded JSON.

### .update(model, id, data) -> Object `async`

### .delete(model, id) -> Boolean `async`