# Serializer

A serializer serializes a resource graph by starting at an input node (a resource)
and traversing that resource's relationships while building a formatted JSON object
that the Router will send back to the client. Restle comes with the JSON API serializer,
but a custom serializer be easily created by studying the Resource, ResourceArray, and
Relationship interfaces.

A serializer requires two methods: `serializeResource` and `serializeResourceArray`.

## serializeResource(router, resource) -> Object

The serializer will be passed an instance of a Router, so that the serializer will have
necessary information like `namespace` and `port`. This is an example of the JSON API serializer
that is serializing a single resource.

```js
// an example Resource instance
{
  type: 'user',
  id: '1234',
  attributes: { /*...*/ },
  relationships: { /*...*/ },
}

// serialized output
{
  links: {
    self: '/api/users/1234',
  },
  data: {
    type: 'user',
    id: '1234',
    attributes: {
      name: 'Dylan Slack',
      email: 'dylanslack@gmail.com',
    },
    relationships: {
      pets: {
        links: {
          self: '/api/users/1234/relationships/pets',
          related: '/api/users/1234/pets',
        }
        data: [{
          type: 'animal',
          id: '1',
        }, {
          type: 'animal',
          id: '2',
        }],
      },
    },
  },
  included: [{
    id: '1',
    type: 'animal',
    attributes: {
      name: 'Spot',
      age: 4,
    },
    relationships: {
      habitats: {
        links: {
          self: '/api/animals/1/relationships/habitats',
          related: '/api/animals/1/habitats',
        },
        data: [{
          id: '3',
          type: 'habitat',
        }],
      },
      owner: {
        links: {
          self: '/api/animals/1/relationships/owner',
          related: '/api/animals/1/owner',
        },
        data: {
          id: '1234',
          type: 'user',
        },
      },
    },
  }],
}

```
## serializeResourceArray(router, resourceArray) -> Object

The serializer will be passed an instance of a Router, so that the serializer will have
necessary information like `namespace` and `port`. 
