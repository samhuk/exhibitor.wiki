Run `npm i -S exhibitor`

Ensure you have some React components, for example:

```tsx
// src/button.tsx
import './button.scss'
export const render = (props: { onClick: ..., color: ... }) => (
  <button>...</button>
)
export default render
```

Create an exhibit file for your components:

```typescript
// src/button.exh.ts
import exhibit from 'exhibitor'
import Button from './button'

exhibit(Button, 'Button')
  // Define any default values for props
  .defaults({
    onClick: () => undefined,
    color: 'default',
    ...
  })
  // Define which props correspond to events of the component
  .events({
    onClick: true,
  })
  // Define miscellaneous options
  .options({ group: 'Final Review' })
  // Define variants with varying prop values
  .variant('Green', defaultProps => ({
    ...defaultProps,
    color: 'green',
  }))
  .variant(...)
  // Group variants together
  .group('Large', ex => ex
    .defaults(p => {
      ...p,
      size: 'large'
    })
    .variant('Green', p => {
     ...
    })
    ...
  ...
  .build()
```

Run `npx exhibitor start`

Optionally, a configuration file can be used for the `start` command of the Exhibitor CLI:

```jsonc
// exh.config.json
{
  "$schema": "https://raw.githubusercontent.com/samhuk/exhibitor/master/src/cli/config/schema.json", 
  "include": ["./src/**/*.exh.ts"],
  "watch": ["./src/**/*"],
  "rootStyle": "./styles.scss",
  "site": {
    "title": "MyOrg Component Library",
    "host": "localhost",
    "port": 4001
  },
  "verbose": true
}
```

`npx exhibitor start -c ./exh.config.json --verbose`