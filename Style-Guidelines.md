[jQuery Core Style Guidelines](http://docs.jquery.com/JQuery_Core_Style_Guidelines) apply unless otherwise noted.

## Strings
Strings should always use double-quotes instead of single-quotes. This makes inline concatenation for simple strings easier and phrases like "Can't".

The exception is strings that will end up in user output directly, for those we use single quotes (and double-quotes for HTML attributes). This way it is easily to recognize whether a string is only for internal use (or later put through escaping later), or whether it is directly intended for HTML output.

## Naming
Use lowerCamelCase when naming functions or variables.

### Functions
For functions lowerCamelCase is helpful to distinguish between php native functions and ours (since php's are always `lower_underscored`). For example `getRealIpAddr`.


Verb phrases are preferred for class methods: use `getPageText()` or `isAwesome()` instead of `pageText()` or `awesome()`.

### Global
Global names should start with the "swarm" prefix for consistency. Especially for variables, this makes it easy to see where a global is used and where a variable is supposed to be local, in larger files.

## Inline documentation

For both PHP and JavaScript the Doxygen documentation style is used.

Annotations in use:

* `@param varName varType: description` function argument<br>the description is optional. The varName should start with $ in PHP. Primitive types in PHP should be lowercase and class names in their normal form (`string`, `int`, `bool`, `array`, `TestSwarmContext`, ..), in JavaScript they should match the constructor names (`String`, `Number`, 'Boolean`, `Array`, `jQuery`, ..).
* `@return varType: description` function return value
* `@var varName varType: description` PHP class member. Descriptions like "public" or "static" need not be put in the descriptions since those keywords should be right underneath this line in the actual member definition.
* `@since softwareVersion` Since when something has been added to the software. Should mostly only be used on a file-level and for global functions. If multiple classes exist in a single file or if individual methods are added to a class later on, then the `@since` should be added to those methods individually as well. Otherwise they inherit from the file-wide annotations.
* `@author developer` Same behavior as `@since`.
* `@actionParam paramName paramType: description` Used above the `Action::doAction` methods to describe how the API should be used. Does not relate to the actual `Action::doAction` methods as those don't take any arguments. a `paramType` for the request can be:
 * `string`
 * `int`: HTTP requests don't support integers natively, so this is just suggestive, but it indicates that PHP will retrieve them through `intval()`.
 * `array`: Numerical array like `paramName[]=..&paramName[]=..`.
 * `bool`: Key only has to exist, value is ignored (`foo=bar & paramName= & baz=quux` would trigger it)
* `@actionMethod` . For Action classes, like `@actionParam` is. Indicates POST or GET requirements. Otherwise either is allowed.
* `@actionNote`. For Action classes, like `@actionParam` is. Indicates any additional information.

Example for JavaScript:

```javascript
/**
 * @param baz String: Description
 * @param quux Boolean
 * @return Array
 */
function fooBar( baz, quux ) {
  /* .. */
}
```
Example for PHP:

<!-- actually PHP but Github-wiki doesn't support that highlight format yet, js looks pretty good -->
```javascript
	/**
	 * @param $context TestSwarmContext
	 * @param $userAgent string: The raw User-Agent string.
	 * @return BrowserInfo
	 */
	public static function newFromContext( TestSwarmContext $context, $userAgent ) {
		$bi = new BrowserInfo();
		$bi->context = $context;
		$bi->parseUserAgent( $userAgent );
		return $bi;
	}
```

## Operators

### if, else

Contrary to JavaScript, PHP has a dedicated syntax for `elseif`. Please use that instead of `else if`. They have [subtly different meanings](http://php.net/elseif):

<!-- actually PHP but Github-wiki doesn't support that highlight format yet, js looks pretty good -->
 
```javascript
// This code using "else if":
if ( $foo == 'bar' ) {
        echo 'Hello world';
} else if ( $foo == 'Bar' ) {
        echo 'Hello world';
} else if ( $baz == $foo ) {
        echo 'Hello baz';
} else {
        echo 'Eh?';
}
 
// Is actually interpreted as (missing curly braces inserted):
if ( $foo == 'bar' ) {
        echo 'Hello world';
} else {
        if ( $foo == 'Bar' ) {
                echo 'Hello world';
        } else  {
                if ( $baz == $foo ) {
                        echo 'Hello baz';
                } else {
                        echo 'Eh?';
                }
        }
}
```

And the latter has poorer performance.