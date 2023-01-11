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