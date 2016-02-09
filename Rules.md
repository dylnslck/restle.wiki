# Rules

Rules define the read, write, and validate permissions for the API's schemas. It mirrors the schemas object.

Here's an example:
```js
const jwt = require('jsonwebtoken');

const auth = req => new Promise((resolve, reject) => {
  jwt.verify(req.get('authorization'), process.env.SECRET, (err, valid) => {
    if (err) return reject(err);
    return resolve(valid);
  });
});

const rules = {
  user: {
    attributes: {
      email: {
        $validate: /^[^@\s]+@[^@\s]+\.[^@\s]+$/,
      }
      password: {
        $read: false,
      },
    },
    relationships: {
      bank: {
        $read: auth,
        $write: auth,
      }
    }
  }
}
```

## Rules Object Content
The `$read`, `$write`, and `$validate` members can be present in any object within rules, include the rules object itself. All three members must be a boolean, a function that returns a boolean, or a function that returns a promise that resolves to a boolean. The `$validate` member can also be a regular expression.

The arguments for `$read` and `$write` are `req` and `models`. The `req` argument is the Express.js request object, and the `models` argument is the app's model registry.

### `*.$read(req, models)`
This function defines if the field is readable by the client.
```js
const rules = {
  user: {
    attributes: {
      password: {
        $read: false,
      },
    },
  }
}
```

### `*.$write(req, models)`
This function defines if the field is writable by the client.
```js
const rules = {
  user: {
    attributes: {
      password: {
        $write(req, models) {
          return doSomething(req),
        },
      },
    },
  }
}
```

### `*.$validate(val)`
This function prevents writing to this field if the input value is invalid.
```js
const rules = {
  user: {
    attributes: {
      email: {
        $validate: /^[^@\s]+@[^@\s]+\.[^@\s]+$/,
      }
    },
  }
}
```
