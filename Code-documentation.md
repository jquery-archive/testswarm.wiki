## Globals

Everywhere (from init):

* `$swarmInstallDir` (string)
This is the absolute path of the directory where the TestSwarm install is located in the file system.
* `$swarmContext` (TestSwarmContext)
Primary instance of the `TestSwarmContext` class. Should be used as little as possible. In general only within an entry point file (`index.php`, `api.php`). In any other environment the current context should be used from within the enclosing class.

## Settings <a name="wiki-Settings"></a>

It's not required to define all settings in `testswarm.ini`. Only the ones you need to override have to be defined there. The others can be commented out or left out entirely. The application will populate them with the defaults automatically. The default sample INI ([`./config/config-sample.ini`](https://github.com/jquery/testswarm/blob/master/config/config-sample.ini)) contains more information about each setting. Refer to that file for documentation on the settings.