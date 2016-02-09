# Relationship

`Relationships` are the edges between `Resources` and `ResourceArrays`. A relationship
instance provides the methods necessary for accessing a relationship's parent
`Resource` or a relationship's child, which can be either a `Resource` or `ResourceArray`
depending on that relationship's multiplicity.

![Resource Graph](/assets/images/resource-graph.png)

Accessing a relationship instance is done via either a instantiated model or resource.

```js
app.model('user').findResource('1234').then(user => {
  const petsRelationship = user.relationship('pets'); // Relationship
});
```

## API

### .parent() -> Resource

TODO: Determine if this method is necessary.

Returns the parent resource of a relationship.

```js
app.model('user').findResource('1234').then(user => {
  const parent = user.relationship('pets').parent(); // Resource

  // parent === user
});
```

### get .child() -> (Resource|ResourceArray) `async`

TODO: Determine if this method is necessary.

Returns the child resource or resource array, depending on the relationship's
multiplicity.

```js
app.model('user').findResource('1234').then(user => {
  const relationship = user.relationship('pets'); // Relationship
  const pets = relationship.child(); // ResourceArray
});

app.model('user').findResource('1234').then(user => {
  const relationship = user.relationship('company'); // Relationship
  const company = relationship.child(); // Resource
});

```
### set .child(resource|resourceArray|id) -> (Resource|ResourceArray) `async`

TODO: Determine if this method is necessary.

Sets the relationship's child to either a resource, resource array, or in the case
that the argument is an id, a lookup of the appropriate resource with id `id`.

```js
app.model('user').findResource('1234').then(user => {
  const relationship = user.relationship('company'); // Relationship

  return relationship.set('456');
}).then(company => {
  // Resource
});
```

### .append(resource|resourceArray|id) -> (Resource|ResourceArray) `async`

Appends a resource, resource array, or id to a relationship with a multiplicity
of `many`. If you append an id, Restle will perform a lookup for that resource with
the matching `id` and `type`, then append it to the relationship and persist it.

```js
const Promise = require('bluebird');
const find = {
  animal: app.model('animal').findResource('1234'),
  user: app.model('user').findResource('1234'),
};

Promise.props(find).then(resources => {
  const animal = resources.animal;
  const user = resources.user;

  return user.relationship('pets').append(animal);
}).then(animal => {
  // Resource
});
```
