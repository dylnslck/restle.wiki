# Model

A model wraps around a schema and exposes useful methods for retrieving, creating, updating, and deleting resources. Restle internally instantiates models when ```app.register(schemas)``` is called.

```js
app.register({
  user: {
    attributes: {
      name: { type: 'string' },
      email: { type: 'string' },
      password: { type: 'string' },
      age: { type: 'number' },
      username: { type: 'string' },
    },
    relationships: {
      pets: { type: 'animal', multiplicity: 'many' },
      company: { type: 'company', multiplicity: 'one' },
    },
  },
});

app.ready(() => {
  const user = app.model('user'); // Model
});
```

## API

### .find(options) -> ResourceArray `async`

Finds resources that match the `options` criteria.

```js
app.model('user').find({
  page: { offset: 20, limit: 40 },
  sort: { name: 'asc', age: 'desc' },
  fields: { password: false },
  include: { pets: false }
  filter: {
    age: { $gt: 20, $lte: 10 },
    name: { $in: [ 'Billy', 'Bob' ] },
    username: 'billybob',
  },
}).then(users => {
  // ResourceArray
});
```

The `options` argument allows for pagination, sorting, sparse fieldsets, filtering,
and related resource inclusion. These data fetching mechanisms are defined in the
[JSON API specification](http://jsonapi.org/format/#fetching).

The following operators are allowed by filtering:

1. **$gt** - greater than
2. **$gte** - greater or equal than
3. **$lt** - less than
4. **$lte** - less or equal than
5. **$eq** - equal to
6. **$neq** - not equal to
7. **$in** - includes

The omission of an operator, such as the `username` filter in the example above,
assumes that the `$eq` operator should be invoked.

### .findOne(options) -> Resource `async`

Returns the first object found matching the options criteria. This is identical to `find` but extracts the first resource.

### .findResource(id) -> Resource `async`

Finds a single resource that is identified by `id`.

```js
app.model('user').findResource('1234').then(user => {
  // Resource
});
```

### .findRelated(id, relationship, options) -> (Resource|ResourceArray) `async`

Retrieves the resource(s) related to a particular resource identified by `id` according
to the relationship `relationship`. You can pass the same options as you would in `.find`.
A relationship with multiplicity of `many` returns a `ResourceArray`, and a relationship
with a multiplicity of `one` returns a `Resource`.

```js
// pretend user `1234` has a ton of pets
app.model('user').findRelated('1234', 'pets', {
  page: { offset: 20, limit: 40 },
  filter: {
    age: { $gt: 2, $lte: 5 },
    species: 'hamster',
  },
}).then(pets => {
  // ResourceArray
});

app.model('user').findRelated('1234', 'company').then(company => {
  // Resource
});
```

### .create(data) -> Resource `async`

Persists a record in the database and creates a resource. The `data` object must be a flattened
JSON with attributes and relationships, which are represented by ids.

```js
app.model('user').create({
  name: 'Dylan',
  email: 'dylanslack@gmail.com',
  password: 'supersecret',
  pets: [ '1', '2', '3' ],
  company: '4',
}).then(user => {
  // Resource
});
```

### .update(id, data) -> Resource `async`

Updates a record in the database and creates a resource. The `data` object must be a flattened
JSON with attributes and relationships, which are represented by ids. Missing attributes
and relationships are not interpreted as `null`.

```js
app.model('user').update('1234', {
  name: 'Dylan Slack',
}).then(user => {
  // Resource
});
```

### .delete(id) -> Boolean `async`

Deletes a record from the database and returns `true` if that operation succeeded.

```js
app.model('user').delete('1234').then(success => {
  // Boolean
});
```
