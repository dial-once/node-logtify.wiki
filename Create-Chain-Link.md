In order to create a new Chain Link, there are some things that you need to keep in mind.

Coming out from the way the chain works, the minimum requirements for a new Chain Link are the following:
* Be a constructor, accepting 2 parameters: ``settings {Object}`` and ``utility {Object}``
* Contain a property, referencing a next chain link
* Contain a ``handle`` function, that accepts a ``message {Object}``
* Contain a ``link`` function, that accepts a ``nextLink {Object}``
* Contain a ``next`` function, that accepts a ``message {Object}`` that passes the message to the next link

### A simple example of a new Chain Link:

ES6 syntax:
```js
class CustomChainLink {
   constructor(settings, utility) {
      this.utility = utility;
      this.settings = settings || {};
      this.nextLink = null;
   }

   link(next) {
      this.nextLink = next;
   }

   next(message) {
      if (this.nextLink) {
         this.nextLink.handle(message);
      }
   }

   handle(message) {
      // logic
      this.next(message);
   }
}

module.exports = CustomChainLink;
```

### Constructor parameters explanation
``settings`` contains config parameters of the chain

``utility`` is a class with common rules from chain:

``utility.logLevels`` is an ES6 ``Map``, containing <name> - <priority> entries of the log levels.

``utility.getMinLogLevel(settings, chainName)`` - returns min log level based on settings or MIN_LOG_LEVEL_<chainName> environment variable.

### Message structure
Message object is frozen (Immutable), so you won't be able to change it's value. Although you will be able to copy it and modify a copy of it.

The message object contains the following set of properties:

**message.payload:**
```js
{
    level: {'silly'|'verbose'|'debug'|'info'|'warn'|'error'},
    text: {string},
    meta: {
      instanceId: {string},
      notify: {true}, // by default,
      stack: {string}, // in case error was given to log,
      ... (other metadata provided in runtime)
    },
    error: {Error} // in case message was an error
 }
```
Message object also exposes the following function:

**message.getPrefix(settings {Object}, delimiter {string})**

This function returns a prefix for the message based on settings and / or env variables.

By default, a delimiter is ``:``

### Additional features
If you want to allow user to pre-configure your chain link, you need to instead of the exposing a class:
```js
module.exports = CustomChainLink;
```
expose the wrapper function:
```js
module.exports = (configs) => {
   // some logic, validation, etc
   return {
      config: configs,
      class: CustomChainLink
   };
}
```

This way the chain will take the given configs, merged with the original chain's settings and pass it to the constructor of a ``class`` during the chain link initialization.

### Exposing an [adapter](https://github.com/dial-once/node-logtify/wiki/Create-Adapter)
expose the wrapper function:
```js
module.exports = (configs) => {
   // some logic, validation, etc
   return {
      config: configs,
      class: CustomChainLink,
      adapter: {
         name: 'unicorn',
         class: MyCustomChainLink
      }
   };
}
```

After this point, when a user includes your chain link into a chain, he the adapter will be automatically initialized and will be then accessible via:
```js
const { unicorn } = require('logtify')(...);
```

## Presets
Chain may get some presets as part of the settings. You can create yours and process them within your particular chain link:
```js
class CustomChainLink {
   constructor(settings, utility) {
      if (settings.presets) {
         this.presets = settings.presets; // {Array} of strings
      }
   }
}
```

### References:
### [Create Adapter](https://github.com/dial-once/node-logtify/wiki/Create-Adapter)