* If running inside VMware, enable processor option `Virtualize Intel VT-x/EPT or AMD-V/RVI`
    * This was needed for WSL, it may not be needed for Docker, I don't know...
* Don't forget to update `nvm` to latest version before installing Node.js
    * `npm` couldn't run with when older version of `nvm` was used.
* Increase Composer's timeout if experiencing random failures during initial setup
    * Add entry `"process-timeout": 2000` into `./composer.json > config` section
