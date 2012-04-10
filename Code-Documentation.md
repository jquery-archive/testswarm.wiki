## Classes

TestSwarm (as of 1.0.0) is programmed in an [object-oriented](https://en.wikipedia.org/wiki/Object-oriented_programming) way and based around the principle of "context". A short overview of the main classes follows.

### BrowserInfo

Given a user agent string this class parses into an object and extracts information about the client. Such as browser name, version and operating system. It also tries to find the "TestSwarm user agent ID" from the `useragents.ini` file. We use the [phpbrowscap](https://github.com/garetjax/phpbrowscap) library for parsing.

### Database

Although right now the only supported database backend is MySQL, the Database class abstracts most MySQL specific methods so that it is fairly easy to change this later on. It also offers various convenience methods  (such as `getOne`, `getRow` and `getRows`), and uses proper context based calls to the underlying php functions (e.g. methods like `mysql_error` and `mysql_insert_id` are always called with the connection object in case multiple connections are active).

### WebRequest

Abstraction for accessing request data (`$_GET`, `$_POST`, `$_SESSION` and IP-address). Also provides several convenience methods such as `wasPosted()`, `getBool, `getInt`, `getArray` and `getVal( key, defaultValue )`.

### TestSwarmContext

The above and other classes are lazy loaded when they are needed. Both the class files themselves are lazy-loaded using the PHP Autoloader and the initialization of the classes is done on-the-fly when they are first needed and the instance is cached from there for re-use.

### Action

The base class for all actions. Actions are the front-end independent logic. Pages and APIs use these to get the information in a structured format.

### Page

Formats the skin for `index.php` requests and Page-extending classes implement page specific output, gathered from one or more instances of Action classes.

## Globals

As of TestSwarm 1.0.0 TestSwarm practically uses zero globals. There are however 2 global variables used in some legacy functions that will be phased out later.

* `$swarmInstallDir` (string)
This is the absolute path of the directory where the TestSwarm install is located in the file system.

* `$swarmContext` (TestSwarmContext)
Primary instance of the `TestSwarmContext` class. Should be used as little as possible. In general only within an entry point file (`index.php`, `api.php`). In any other environment the current context should be used from within the enclosing class.

* `swarmAutoLoadClasses` (array)

## Settings <a name="wiki-Settings"></a>

It's not required to define all settings in `testswarm.ini`. Only the ones you need to override have to be defined there. The others can be commented out or left out entirely. The application will populate them with the defaults automatically. The default sample INI ([`./config/testswarm-sample.ini`](https://github.com/jquery/testswarm/blob/master/config/testswarm-sample.ini)) contains more information about each setting. Refer to that file for documentation on the settings.