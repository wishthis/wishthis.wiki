wishthis uses [Fomantic UI](https://fomantic-ui.com/) for its frontend.

To update fomantic-ui run the following commands:

```
yarn upgrade fomantic-ui
cd node_modules/fomantic-ui
npx gulp install
npx gulp build
```

or as a one-liner

```
yarn upgrade fomantic-ui && cd node_modules/fomantic-ui && npx gulp install && npx gulp build && cd ../..
```