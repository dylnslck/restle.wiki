# Restle

## API

### Restle(options)

Create a new Resle app.

```js
const app = new Restle({
  router: { port: 1337, namespace: 'api' },
});
```

### .model(name) -> Model

Returns a Model instance with the matching name from Restle's model registry.

```js
const model = app.model('user');
```

### .register(schemas)

Registers all the schemas and instantiates Restle's model registry. If the schemas key is missing from the constructor options argument, then this method must be called externally before the app will be ready.

```js
app.register({
  user: {
    attributes: { /*...*/ },
    relationships: { /*...*/ },
  },
});
```

### .ready(cb)

Fires before a request touches the adapter. If this function takes one argument, then the callback is fired before every request. This is an opportunity to perform things like authentication and logging.

### .before(event, cb)

### .after(event, cb)

