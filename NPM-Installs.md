## Install Latest NPM Release

```bash
npm install --save @angular/flex-layout@latest @angular/cdk@latest
```

> For recent fixes and code merges that have **not yet been released to NPM**, you should install from HEAD.

### Install from Nightly Build (HEAD)

You can install latest, nightly builds from master/HEAD using:

```bash
npm install angular/flex-layout-builds angular/cdk-builds --save
```

or 

```bash
yarn add angular/flex-layout-builds angular/cdk-builds --save
```

----

> Developers may need to first clear their existing `node_modules` directory using:
```bash
rm -rf node_modules/
npm install
```