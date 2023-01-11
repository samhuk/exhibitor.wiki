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

This will create a new directory called "my-component-library", then installs some required packages including Exhibitor. It then runs the `init` command of the Exhibitor CLI which performs a series of setup steps such as creating a blank Exhibitor Configuration file, an example component, and ensuring that required packages have been installed.

For information on how to define and supply configuration for the Exhibitor CLI, see the [Defining and Supplying Configuration](https://github.com/samhuk/exhibitor/wiki/Defining-and-Supplying-Configuration) page.

For information on how to expose your React components to Exhibitor, see the [Javascript API Reference](https://github.com/samhuk/exhibitor/wiki/Javascript-API-Reference) page