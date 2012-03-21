[jQuery Core Style Guidelines](http://docs.jquery.com/JQuery_Core_Style_Guidelines) apply unless otherwise noted.

## Strings
Strings should always use double-quotes instead of single-quotes. This makes inline concatenation for simple strings easier and phrases like "Can't".

The exception is echo'ing of HTML strings which use single quotes (and double-quotes for HTML attributes).

## Naming
Use lowerCamelCase when naming functions or variables.

### Functions
For functions lowerCamelCase is helpful to distinguish between php native functions and ours (since php's are always `lower_underscored`). For example `getRealIpAddr`.


Verb phrases are preferred for class methods: use `getPageText()` or `isAwesome()` instead of `pageText()` or `awesome()`.

### Globals
Global variable names should start with "swarm" for consistency. Also makes it easy to see where a global is used and where a variable is supposed to be local.

## Operators

### if, else

Contrary to JavaScript, PHP has a dedicated syntax for `elseif`. Please use that instead of `else if`. They have [subtly different meanings](http://php.net/elseif):

<!-- actually PHP but Github-wiki doesn't support that yet, js looks pretty good -->
 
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