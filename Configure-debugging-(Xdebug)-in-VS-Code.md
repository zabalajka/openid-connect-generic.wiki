1. Follow steps in [How to setup the plugin development environment](https://github.com/oidc-wp/openid-connect-generic/wiki/How-to-setup-the-plugin-development-environment)
0. Enable debugging mode by running `npx wp-env start --xdebug`
   * If you get error about mismatch between installed PHP version (7.x) and Xdebug (which requires >=8.0), you need to install specific version of Xdebug
      * Workaround: modify file `./node_modules/@wordpress/env/lib/init-config.js:L172` and change `RUN if [ -z "$(pecl list | grep xdebug)" ] ; then pecl install xdebug ; fi` to `RUN if [ -z "$(pecl list | grep xdebug)" ] ; then pecl install xdebug-3.1.6 ; fi` ([see this issue](https://github.com/WordPress/gutenberg/issues/46635))
0. Create new configuration in VS Code 
    ```
    {
        "name": "Listen for Xdebug",
        "type": "php",
        "request": "launch",
        "port": 9003,
        "pathMappings": {
            "/var/www/html/wp-content/plugins/openid-connect-generic/includes": "${workspaceRoot}/includes", // to handle breakpoints in plugin
            "/var/www/html/": "${workspaceRoot}/wordpress" // [optional] to handle breakpoints in WordPress code
        }
    }
    ```
0. Insert breakpoint in `includes/openid-connect-generic-settings-page.php`
0. Launch debugging session from VS Code
0. Open plugin settings page, breakpoint should hit

### Troubleshooting
* Add line `xdebug_info();` to the `wordpress/index.php`. When opening any page, there should be Xdebug's output appended.
* [Linux] It was not possible to connect from container to host (172.x.x.1:9003). I have no idea how to fix that. As a workaround, I modified `./node_modules/@wordpress/env/lib/init-config.js` and included line `RUN echo 'xdebug.client_host=192.168.2.5' >> /usr/local/etc/php/php.ini` to explicitly define host physical address. ([possible fix?](https://github.com/docker/for-linux/issues/264#issuecomment-759737542))