## Globals

Everywhere (from init):

* `$swarmInstallDir` (string)
This is the absolute path of the directory where the TestSwarm install is located in the file system.
* `$swarmConfig` (associative array)
Contains all [settings](#wiki-Settings).
* `$swarmDB` (Database)
* `$swarmRequest` (WebRequest)

Only on index.php:

* `$swarmBrowser` (BrowserInfo)

Only on usersession pages:

* `$username` (string)
* `$user_id` (int)
* `$client_id` (int)


## Settings <a name="wiki-Settings"></a>

It's not required to define all settings in `testswarm.ini`. Only the ones you need to override have to be defined. The others can be commented out or left out entirely. The application will populate them with defaults. The default sample INI ([`./config/config-sample.ini`](https://github.com/jquery/testswarm/blob/master/config/config-sample.ini)) contains more information about each setting. Refer to that file for documentation on the settings.

## Classes

### BrowserInfo

### Database

### WebRequest