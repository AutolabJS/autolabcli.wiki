Sinon is a standalone test spies, stubs and mocks for JavaScript. Sinon helps eliminate complexity in tests by allowing you to easily create so called test-doubles. This is useful in unit tests where we can mock the dependencies of the module under test and only test if the module is performing as expected.

## Installation

Install sinon as dev-dependency using npm -

``npm install sinon --save-dev``

## Test Doubles

Sinon splits test-doubles into three types:

* **Spies**, which offer information about function calls, without affecting their behavior
* **Stubs**, which are like spies, but completely replace the function. This makes it possible to make a stubbed function do whatever you like — throw an exception, return a specific value, etc
* **Mocks**, which make replacing whole objects easier by combining both spies and stubs

## Spies
Spies are the simplest part of Sinon, and other functionality builds on top of them.
The primary use for spies is to gather information about function calls. You can also use them to help verify things, such as whether a function was called or not and if the function has been called with right parameters.

```Javascript
const user = {
  setName: function(name){
    this.name = name;
  }
}

//Create a spy for the setName function
const setNameSpy = sinon.spy(user, 'setName');

//Now, any time we call the function, the spy logs information about it
user.setName('Darth Vader');

expect(setNameSpy).to.have.been.calledWith('Darth Vader'); //using sinon-chai

//Important final step - remove the spy
setNameSpy.restore();
```
## Stubs

Stubs have all the functionality of spies, but instead of just spying on what a function does, a stub completely replaces it. In other words, when using a spy, the original function still runs, but when using a stub, it doesn’t.

To create an anonymous stub -
```Javascript
var stub = sinon.stub();
```
To call a fake function instead of an existing function -
```Javascript
stub(myObj, 'myMethod').callsFake(myFakeMethod)
```
Here we are faking the _myMethod_ of _myObj_ object with _myFakeMethod_. So, when the test runs, _myFakeMethod_ runs instead of _myMethod_ whenever its called.

## Sinon Sandboxes

Sandboxes removes the need to keep track of every fake created, which greatly simplifies cleanup. Since we might need to stub global object like console, it is better to do it inside the sandbox and restore the stubs after each test.

To create a sandbox -
```Javascript
var sandbox = sinon.createSandbox();
```
An Example -
```Javascript
cont myAPI = { hello: function () {} };
const sandbox = sinon.createSandbox();

describe('myAPI.hello method', function () {

    beforeEach(function () {
        // stub out the `hello` method
        sandbox.stub(myAPI, 'hello');
    });

    afterEach(function () {
        // completely restore all fakes created through the sandbox
        sandbox.restore();
    });

    it('should be called once', function () {
        myAPI.hello();
        sinon.assert.calledOnce(myAPI.hello);
    });

    it('should be called twice', function () {
        myAPI.hello();
        myAPI.hello();
        sinon.assert.calledTwice(myAPI.hello);
    });
});
```

## References
* [Sinon.js](http://sinonjs.org/releases/v4.2.2/)

