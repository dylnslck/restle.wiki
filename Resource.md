# Resource

A resource is a piece of data retrieved from the schema's adapter. Resources are
made up of attributes and relationships and provide the methods necessary for
easily manipulating them.

```js
app.model('user').findResource('1234').then(user => {
  // Resource
});
```

## API

### .fetch(relationship) -> (Resource|ResourceArray) `async`

Returns the resource(s) related to the resource. If the relationship's multiplicity
is `many`, it will return a ResourceArray, and if the relationship's multiplicity
is `one`, it will return a Resource.

```js
user.fetch('pets').then(pets => {
  // ResourceArray
});

user.fetch('company').then(company => {
  // Resource
});
```

### .attribute(attribute) -> (String|Date|Number|Boolean)

Returns the value of the resource's `attribute`.

```js
const name = user.attribute('name'); // Bob
```

### .relationship(relationship) -> Relationship

Returns a Relationship instance.

```js
const pets = user.relationship('pets');
```

### .update(data) -> Resource `async`

Updates and persists the resource. The `data` object must be a flattened
JSON with attributes and relationships, which are represented by ids.

```js
user.update({
  name: 'Billy',
  pets: [ '3', '5' ],
  company: '2',
}).then(billy => {
  // Resource
});
```

### .delete() -> Boolean `async`

Deletes the resource from the database.

```js
user.delete().then(success => {
  // Boolean
});
```
