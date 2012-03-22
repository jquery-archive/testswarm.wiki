## Globals

Everywhere (from init):

* `$swarmInstallDir` (string)
This is the absolute path of the directory where the TestSwarm install is located in the file system.
* `$swarmContext` (TestSwarmContext)
Instance of the main context class which initiates everything else as needed and ensures they are aware of the to other instances and can reach each other via the context parent. Also makes testing easier as there is no dependency on global variables.

Only on usersession pages (soon to be deprecated and removed):

* `$username` (string)
* `$user_id` (int)
* `$client_id` (int)


## Settings <a name="wiki-Settings"></a>

It's not required to define all settings in `testswarm.ini`. Only the ones you need to override have to be defined. The others can be commented out or left out entirely. The application will populate them with defaults. The default sample INI ([`./config/config-sample.ini`](https://github.com/jquery/testswarm/blob/master/config/config-sample.ini)) contains more information about each setting. Refer to that file for documentation on the settings.

## Classes

### BrowserInfo

### Database

### WebRequest

### TestSwarmContext