> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/configurations.html

These constants are defined by the Inphinit framework

Name                | Description
---                 | ---
`INPHINIT_ROOT`     | Contains the physical path from where your project is located
`INPHINIT_PATH`     | Contains the physical path where the `./system` folder of your project is located
`INPHINIT_COMPOSER` | Set to `true` to use `autoloader-composer`, otherwise use `inphinit-autoload`. The default is `false`
`INPHINIT_URL`      | Contains HTTP path from where your project is located
`REQUEST_TIME`      | It is equivalent to `time()`, it is used for some checks, such as cache and temporary files
`EOL`               | Constant for line break equivalent to `chr (10)`, has no special use, is used only to facilitate
`INPHINIT_START`    | Time in microseconds when application started
