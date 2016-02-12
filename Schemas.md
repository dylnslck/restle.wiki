# Schemas
Schemas define the data model for the API. They were designed so that the API follows the [JSON API Specification v1.0](http://jsonapi.org/format/1.0/). There is a [complete example](#example) at the end of this document.

TODO: heterogenous types: '\*', 'type1 type2 [\*]'.

Here is a simple example of a `store` schema and an `item` schema:
```js
const schemas = {
  store: {
    attributes: {
      name: { type: 'string' },
    },
    relationships: {
      inventory: { type: 'item', multiplicity: 'many' },
    },
  },
  item: {
    attributes: {
      price: { type: 'number' },
    },
    relationships: {
      store: { type: 'store', multiplicity: 'one' },
    },
  },
};
```
> _**Note**: Remember that the schema doesn't have to be pure JSON. It's JavaScript after all..._

## Schemas Object Content

### `schema.attributes`
Contains the [attributes](http://jsonapi.org/format/#document-resource-object-attributes) of the schema. It must not contain an `id` member because Restle defines this implicitly.
```js
const schemas = {
  user: {
    attributes: {},
  },
};
```

#### `attribute.type`
A required member that defines the attribute's type. It must be a string and the valid types are defined by the schema's adapter.
```js
const schemas = {
  user: {
    attributes: {
      first_name: { type: 'string' },
    },
  },
};
```

#### `attribute.default`
An optional member that defines the initial value of the attribute if not specified when created. It must be a value of the attribute's type, a function of the attribute's type, or a function that returns a promise that resolves to a value of the attribute's type.
```js
const schemas = {
  user: {
    attributes: {
      date_created: { type: 'date', default: Date.now },
    },
  },
};
```

#### `attribute.trigger`
An optional member that updates the value of the attribute each time the resource is updated. It must be a function of the attribute's type, or a function that returns a promise that resolves to a value of the attribute's type.
```js
const schemas = {
  user: {
    attributes: {
      last_modified: { type: 'date', trigger: Date.now },
    },
  },
};
```

#### `attribute.transforms`
If this member is present, it must contains at least one of two functions that transform attribute data.
```js
const schemas = {
  user: {
    attributes: {
      password: { type: 'string', transforms: {} },
    },
  },
};
```

##### `transforms.in`
A function that intercepts input data to the API before it reaches the adapter. The function must take only 1 parameter of the attribute's type. Also, the function must return a value of the attribute's type or return a promise that resolves to a value of the attribute's type.
```js
const schemas = {
  user: {
    attributes: {
      password: {
        type: 'string',
        transforms: {
          in: bcrypt,
        },
      },
    },
  },
};
```

##### `transforms.out`
A function that intercepts output data to the API after it leaves the adapter. The function must take only 1 parameter of the attribute's type. Also, the function must return a value of the attribute's type or return a promise that resolves to a value of the attribute's type.
```js
const schemas = {
  user: {
    attributes: {
      date_created: {
        type: 'date',
        transforms: {
          out: Date,
        },
      },
    },
  },
};
```

#### `attribute.unique`
An optional member that defines whether another resource based on this schema may contain the same value for this attribute. If the member is present, no other resource based may contain the same value.
```js
const schemas = {
  user: {
    attributes: {
      email: { type: 'string', unique },
    },
  },
};
```

#### `attribute.required`
An optional member that defines whether this attribute may be null. If the member is present, it must not be null.
```js
const schemas = {
  user: {
    attributes: {
      username: { type: 'string', required },
    },
  },
};
```

### `schema.relationships`
Contains the [relationships](http://jsonapi.org/format/#document-resource-object-relationships) of the schema.
```js
const schemas = {
  user: {
    relationships: {},
  },
};
```

#### `relationship.type`
A required member that defines the relationship's type. It must be a defined schema and registered with Restle.
```js
const schemas = {
  user: {
    relationships: {
      comments: { type: 'comment' },
    },
  },
};
```

#### `relationship.multiplicity`
A required member that defines the relationship's multiplicity. It must be one of `one` or `many`.
```js
const schemas = {
  user: {
    relationships: {
      comments: { multiplicity: 'many' },
    },
  },
};
```

#### `relationship.required`
An optional member that defines whether this relationship may be null. If the member is present, it must not be null.
```js
const schemas = {
  user: {
    relationships: {
      hometown: { type: 'city', required },
    },
  },
};
```

### `schema.adapter`
An optional member that overrides the top-level Restle adapter for this schema.
```js
const pg = require('restle-adapter-pg');

const schemas = {
  user: { adapter: pg },
};
```


## Example
```js
const Promise = require('bluebird');
const bcrypt = require('bcrypt');

const hash = password => Promise.promisify(bcrypt.hash)(password, 10);

const schemas = {
  user: {
    attributes: {
      email: { type: 'string', required, unique },
      password: { type: 'string', transforms: { in: hash }, required },
      first_name: { type: 'string' },
      last_name: { type: 'string' },
      date_created: { type: 'date', default: Date.now },
      last_modified: { type: 'date', trigger: Date.now },
    },
    relationships: {
      highlights: { type: 'highlight', multiplicity: 'many' },
      libraries: { type: 'library', multiplicity: 'many' },
    },
  },
  highlight: {
    attributes: {
      range: { type: 'string', required },
      index: { type: 'number', required },
      text: { type: 'string', required },
      date_created: { type: 'date', default: Date.now },
      last_modified: { type: 'date', trigger: Date.now },
    },
    relationships: {
      author: { type: 'user', multiplicity: 'one' },
      libraries: { type: 'library', multiplicity: 'many' },
      url: { type: 'url', multiplicity: 'one' },
    },
  },
  library: {
    attributes: {
      name: { type: 'string', required },
      date_created: { type: 'date', default: Date.now },
      last_modified: { type: 'date', trigger: Date.now },
    },
    relationships: {
      author: { type: 'user', multiplicity: 'one' },
      highlights: { type: 'highlight', multiplicity: 'many' },
    },
  },
  url: {
    attributes: {
      href: { type: 'string', required, unique },
      date_created: { type: 'date', default: Date.now },
      last_modified: { type: 'date', trigger: Date.now },
    },
    relationships: {
      highlights: { type: 'highlight', multiplicity: 'many' },
    },
  },
};

module.exports = schemas;
```
