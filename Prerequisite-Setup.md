We'll be using the the Angular recommendations for prerequisites. We recommend that everyone use yarn to install node dependencies but NPM will work as well. If you're curious as to why we recommend Yarn, then check out [Yarn: A new package manager for JavaScript](https://code.facebook.com/posts/1840075619545360). We also recommend managing installed node versions via [NVM](https://github.com/creationix/nvm) as it provides the flexibility to switch between multiple installed versions of node. 

The packages and their respective versions are included below: 
  * node: >= 6.9
  * npm:  >= 3.10
  * yarn: >= 0.21

We are also leveraging the Angular CLI project for build management. Angular CLI provides a framework for development, test, build management, and also scaffolding.

## Checking installed versions
```
node --version
npm --version
yarn --version
```

## Installing Angular CLI globally
### Remove existing installs
If you have previously installed Angular CLI then you will want to remove those instances first and then freshly install the new versions. In our example we will be uninstalling both the `>=beta.28` and later versions which have different package names.

### With Yarn
```
yarn global remove angular-cli
yarn global remove @angular/cli
yarn cache clean
```

### With NPM
```
npm uninstall -g angular-cli
npm uninstall -g @angular/cli
npm cache clean
```

### Installing Angular CLI
### With Yarn
```
yarn global install @angular/cli@latest
```

### With NPM
```
npm install -g @angular/cli@latest
```

## Validating your install
The easiest way to validate that everything is installed correctly is to give it a try. Open up a terminal and cd into a starting directory of your choosing. The following commands will create a new Angular project in a a new directory named `my-app`.

```
ng new my-app
cd my-app
ng serve --open
```

You should now be able to open a browser and browse to `http://localhost:4200/`. Congratulations, you're ready to go!

## Additional Notes
The workshop project is a moving target as we're updating some components for the latest release of Angular and will also do so for any releases between now and then so that everything represents the latest stable product. 