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

This will create a new directory, "my-component-library", then initializes a new npm project and installs Exhibitor. It then uses Exhibitor CLI's `init` command to perform a series of setup steps such as:

* Creating a blank Exhibitor Configuration file
* A simple example React component
* Ensures that required packages have been installed.

For information on how to define and supply configuration for the Exhibitor CLI, see the [Defining and Supplying Configuration](https://github.com/samhuk/exhibitor/wiki/Defining-and-Supplying-Configuration) page.

For information on how to expose your React components to Exhibitor, see the [Javascript API Reference](https://github.com/samhuk/exhibitor/wiki/Javascript-API-Reference) page