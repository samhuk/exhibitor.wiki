### Prerequisites

* Exhibitor is powered by [Node.js](https://nodejs.org/en/). Ensure you have Node.js installed on your system.
* Ensure that you have a directory that represents an NPM package. If unsure:
  * Create or `cd` to the directory you would like to have your component library within. For example: `cd my-component-library`
  * Initialize the directory as an NPM package (to be able to install NPM dependencies): `npm init -y`

### Manually

* Install `exhibitor`, `react`, and `react-dom`: `npm i -S exhibitor react react-dom`
* Create a React component:

  ```tsx
  // hello-world.tsx
  import React from 'react'

  export const Greeting = (props: { name: string }) => (
    <div>Hello <b>${props.name}!</b></div>
  )
  ```
* Create an exhibit for your component:

  ```typescript
  // hello-world.exh.tsx
  import exhibit from 'exhibitor'
  import Greeting from './hello-world.tsx

  exhibit(Greeting, 'Greeting')
    .defaults({
      name: 'Hacker'
    })
    .propModifiers([
      {
        label: 'Name',
        type: PropModifierType.TEXT_INPUT,
        init: props => props.name,
        apply: (newName, currentProps) => ({ ...currentProps, name: newName}),
      },
    ])
    .build()
  ```
* Start Exhibitor: `npx exhibitor start`
* Navigate to http://localhost:4001

### `init` CLI command

The CLI `init` command will automatically perform the steps required to get a simple component library up and running with Exhibitor ready to use.

In the parent directory that you want to create the component library in:

For MacOS and Linux (and WSL):

```bash
mkdir my-component-library &&\
  cd my-component-library &&\
  npm init -y &&\
  npm i -S exhibitor &&\
  npx exhibitor init
```

For Windows:

```batch
mkdir my-component-library && cd my-component-library && npm init -y && npm i -S exhibitor && npx exhibitor init
```

### Next Steps

For information on how to define and supply configuration for Exhibitor (e.g. for the `start` Exhibitor CLI command), see the [Defining and Supplying Configuration](https://github.com/samhuk/exhibitor/wiki/Defining-and-Supplying-Configuration) page.

For more information on the Javascript API (e.g. for the `exhibit(...)` function), see the [Javascript API Reference](https://github.com/samhuk/exhibitor/wiki/Javascript-API-Reference) page