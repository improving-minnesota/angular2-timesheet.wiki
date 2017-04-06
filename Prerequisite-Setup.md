We'll with with the Angular recommendations for prerequisites. We recommend that everyone start using yarn to install node dependencies but NPM will work as well. If you're curious as to why we recommend Yarn, then check out (Yarn: A new package manager for JavaScript)[https://code.facebook.com/posts/1840075619545360].

The packages and their respective versions are included below: 
  * node: >= 6.9
  * npm:  >= 3.10
  * yarn: >= 0.21

We are also leveraging the Angular CLI project for build management. Angular CLI provides a framework for development, test, build management, and also scaffolding.

## Installing Angular CLI globally
### Remove existing installs
If you have previously installed Angular CLI then you will want to remove those instances first and then freshly install the new versions. In our example we will be uninstalling both the `>=beta.28` and later versions which have different package names.

### With Yarn
```
yarn global remove angular-cli
yarn global remove @angular-cli
yarn cache clean
```

### With NPM
```
npm uninstall -g angular/cli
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

## Additional Notes
The workshop project is a moving target as we're updating some components for the latest release of Angular and will also do so for any releases between now and then so that everything represents the latest stable product. 