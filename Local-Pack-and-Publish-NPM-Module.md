### Run following command
```sh
npm pack
```

This will create, in the same directory, a tarball named after the name of the project + the version specified in the package.json.

This is exactly what is published to npmjs.org! You can now see what’s inside

```sh
tar -tf packagename-version.tgz
```
Or you can install it in your project to test it in integration.

```sh
cd path/to/your/project/
npm install ../path/to/your/npm/packagename-version.tgz
```

As you can see, ‘npm install’ can either be used to fetch an npm on the official repository, or to install a local one.

Note that each time you’ll run npm install, the previous files will be overridden by the new ones, regardless of the version number, which is pretty convenient!