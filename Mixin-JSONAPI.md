If you're using the JSON API specification for your API, you can install `datx-jsonapi` to take the full advantage of the `datx` library:

```bash
npm install --save datx datx-jsonapi mobx
```

# Polyfilling

The lib makes use of the following features that are not yet available everywhere. Based on your browser support, you might want to polyfill them:

* [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
* [Object.assign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
* [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

# Documentation

  * [Basic configuration](Basic-configuration)
  * [Network configuration](Network-configuration)
  * [Network usage](Network-usage)
  * [Spec compliance](Spec-compliance)
  * [Model](JSONAPI-Model)
  * [Collection](JSONAPI-Collection)
  * [View](JSONAPI-View)
  * [Response](JSONAPI-Response)
  * [Config](JSONAPI-Config)
  * [Utils](JSONAPI-Utils)
  * [TypeScript Interfaces](JSONAPI-Interfaces)