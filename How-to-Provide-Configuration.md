## Creating a Configuration File

Configuration can be defined as either a JSON, Javascript, or Typescript file. See the [Configuration Reference](https://github.com/samhuk/exhibitor/wiki/Configuration-Reference) for what options exist.

Start by creating a configuration file of either type:

### JSON

Defining configuration as JSON is optimal for simple uses of Exhibitor or if the extra capabilities that a programming language provides is not required for your use.

```json
{
  "$schema": "https://raw.githubusercontent.com/samhuk/exhibitor/master/src/common/config/schema.json",
  "rootStyle": "./styles.scss",
  "site": {
    "port": 4002,
    "title": "Test Component Library"
  },
  "verbose": true
}

```

### Javascript

```javascript
module.exports = {
  rootStyle: './styles.scss',
  site: {
    port: 4001,
    title: 'My Component Library',
  },
  verbose: true,
}
```

### Typescript

```typescript
import { Config } from 'exhibitor'

const config: Config = {
  rootStyle: './styles.scss',
  site: {
    port: 4001,
    title: 'My Component Library',
  },
  verbose: true,
}

export default config
```

## Supplying a Configuration File

Your configuration file can be supplied to the Exhibitor CLI like so:

```
npx exhibitor start --config="./exh.config.json"
npx exhibitor start -c "./exh.config.json"
npx exhibitor start -c "./exh.config.ts"
...
```