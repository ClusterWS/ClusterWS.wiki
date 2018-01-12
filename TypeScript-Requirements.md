If you are developing your server with TypeScript and want to use ClusterWS, then don't forget to install typings for `uws` and `node` with:

```js
npm install --save @types/node @types/uws
```

Otherwise, you will get a compilation error, that typings are not found.