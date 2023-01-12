### Prerequisites

Your repository must have `react` and `react-dom` installed (i.e. `npm i -S react react-dom`).

### Installing

Run `npm i -S exhibitor`

### Expose Your Functional React Components to Exhibitor

```typescript
// src/button.exh.ts
import exhibit from 'exhibitor'
import Button from './button' // button.[j|t]sx React component

exhibit(Button, 'Button')
  ...
  .build()
```

For more information about `exhibit()`, see the [Javascript API Reference](https://github.com/samhuk/exhibitor/wiki/Javascript-API-Reference) page.

### Start Exhibitor

Run `npx exhibitor start`

For more information about defining and supplying configuration for Exhibitor CLI, see the [Defining and Supplying Configuration](https://github.com/samhuk/exhibitor/wiki/Defining-and-Supplying-Configuration) page.