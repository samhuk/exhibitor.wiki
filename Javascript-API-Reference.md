The Exhibitor Javascript API allows you to describe how your React components are exposed to Exhibitor.

## `exhibit`

The most important part of the API. This is a function accepting your React component and provides an API to describe how it is exposed to Exhibitor.

**Important Note:** Be sure to end your component exhibit with a call to `.build()`.

Examples:

```typescript
// button.exh.ts

import exhibit from 'exhibitor'

import Button from './button' // I.e. ./button.[t|j]sx

exhibit(Button, 'Button')
```

```typescript
// button.exh.tsx

import exhibit from 'exhibitor'

exhibit(() => <div>Hello World!</div>, 'Button') // Inline component (not advised).
```

`exhibit` returns an API that you use to build-up your component's exhibit:

### `defaults`

Specifies the default props for any proceeding component variants.

Example:

```typescript
exhibit(Button, 'Button')
  .defaults({
    onClick: () => undefined,
    color: 'default',
    iconPosition: 'left',
    text: 'Button Text',
    size: 'normal',
    disabled: false,
  })
```

### `options`

Miscellaneous options for the exhibit.

Example:

```typescript
exhibit(Button, 'Button')
  .options({ group: 'Final Review' })
```

### `events`

Specifies what props of the component correspond to event handlers. For example, this will most likely be functions like `onClick`, `onKeyPress`, `onValueChange`, etc.

When these events occur while the component is being interacted with in the Exhibitor Site, the calls to these event handler functions will be logged in the **Event Log** bottom-bar panel.

![image](https://user-images.githubusercontent.com/10605534/211816745-5b0917db-2780-434d-b2cd-a3edc975d445.png)

Example:

```typescript
exhibit(Button, 'Button')
  .events({
    onClick: true,
    onValueChange: true,
  })
```

### `variant`

Specifies a variant of the component. This enables you to show the component with varying props.

Example (if default props are defined):

```typescript
exhibit(Button, 'Button')
  .defaults({ ... })
  .variant('green', defaultProps => ({
    ...defaultProps,
    color: ButtonColor.GREEN,
  }))
```

Example (if default props are *not* defined):

```typescript
exhibit(Button, 'Button')
  .variant('green', { ... })
```

### `group`

Specify a group of variants. This is useful for grouping variant together that share common base props. For example, if your component has a "darkMode" prop, a "dark" and "light" variant group can be defined.

Groups are represented accordingly in the Exhibitor Site:

![image](https://user-images.githubusercontent.com/10605534/211835670-a702af87-bff7-4b5c-8a2d-79057058a26c.png)

Example:

```typescript
exhibit(Button, 'Button')
  .group('large', ex => ex
    .variant('w/o icon', defaultProps => {
      ...defaultProps,
      size: 'large',
    })
    .variant('w/o icon', defaultProps => {
      ...defaultProps,
      size: 'large',
      iconName: 'paper-plane',
    }))
```

## Complete Example

```typescript
import exhibit from 'exhibitor'

import Button from './button'

exhibit(Button, 'Button')
  .events({
    onClick: true,
  })
  .defaults({
    onClick: () => undefined,
    color: 'default',
    iconPosition: 'left',
    text: 'Button Text',
    size: 'normal',
    disabled: false,
  })
  .options({ group: 'Final Review' })
  .variant('green', p => ({
    ...p,
    color: 'green',
  }))
  .variant('large', p => ({
    ...p,
    size: 'large',
  }))
  .variant('with icon', p => ({
    ...p,
    iconName: 'paper-plane',
    text: 'Send',
  }))
  .build()
```