## Windows

* If running inside VMware, enable processor option `Virtualize Intel VT-x/EPT or AMD-V/RVI`
    * This was needed for WSL, it may not be needed for Docker, I don't know...
* Don't forget to update `nvm` to latest version before installing Node.js
    * `npm` couldn't run with when older version of `nvm` was used.
* Increase Composer's timeout if experiencing random failures during initial setup
    * Add entry `"process-timeout": 2000` into `./composer.json > config` section

## Linux

* Install `curl` via `apt-get` instead of `snap`. ([see this issue](https://github.com/woutervb/snap-curl/issues/2))
* If composer step produces error that says `/app/vendors` is not accessible, try making permissions of `./` (repository) less strict. Files will be downloaded into `./vendor` folder.
* If during `npm start` (which calls `wp-env`) you get access denied for `./wordpress/wp-content/uploads`, try making permissions of `./wordpress` folder less strict. This folder is initially created by Docker temporary user, but `wp-env` runs under your context.