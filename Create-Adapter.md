The aim of an adapter is to ease the syntax or expose some of the features, that a user may be willing to use without progressing along the chain:

A basic adapter should be a class, accepting the following constructor arguments:
* ``chain {Object}`` - instance of a chain
* ``settings {Object}`` - chain settings

Let's take a look at a ``Winston`` adapter, that is a default one, used inside a logger.

Without it, a user will be forced to use the following api to use a logger:
```js
const { chain } = require('logtify')(...);

chain.log('info', 'My message', { metadata: { a: 'b'} });
```

Thanks to a winston adapter, we can do the following:
```js
const { chain, logger } = require('logtify')(...);

logger.info('My message', { metadata: { a: 'b' } });
```
Easy, right?

To create your own adapter, you should do the following:
```js
/**
 if you want to create an adapter for your chain link,
 but use only this particular chain (not push the message further),
 do the following:
**/
const { CustomChainLink } = require ('CustomChainLink');
/**
  Otherwise, use a chain.log function or find your particular
  chain link in chain.chainLinks array
**/
class CustomAdapter {
   constructor(chain, settings){
      this.chain = chain;
      this.settings = settings || {};
      this.chainLink = new CustomChainLink(this.settings, new chain.Utility());
   }
   // your logic
}

module.exports = CustomAdapter;
```
### References:
### [Create a Chain Link](https://github.com/dial-once/node-logtify/wiki/Create-Chain-Link)