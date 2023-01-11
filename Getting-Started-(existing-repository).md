### Prerequisites

Your repository must have `react` and `react-dom` installed (i.e. `npm i -S react react-dom`).

### Installing

Run `npm i -S exhibitor`

### Have React components

Ensure you have some React components, for example:

```tsx
// src/button.tsx
import './button.scss'
export const render = (props: { onClick: ..., color: ... }) => (
  <button>...</button>
)
export default render
```

### Expose Your React Components to Exhibitor

For more information, see the [Javascript API Reference](https://github.com/samhuk/exhibitor/wiki/Javascript-API-Reference) page.

```typescript
// src/button.exh.ts
import exhibit from 'exhibitor'
import Button from './button'

exhibit(Button, 'Button')
  ...
  .build()
```

### Start Exhibitor

Run `npx exhibitor start`

For more information about defining and supplying configuration for Exhibitor, see the [Defining and Supplying Configuration](https://github.com/samhuk/exhibitor/wiki/Defining-and-Supplying-Configuration) page.