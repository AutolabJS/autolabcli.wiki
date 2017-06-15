1. package (Module dependency) diagram for autolabcli application.

1. Choose the ES2015 programming language style and constructs for new code.

1. The view part right now is `console.log`. This is deeply embedded in the application. We need to consolidate the view part to one location so that multiple views can be supported from the same model-controller setup.

1. We will use either caporal.js or commander.js. Sebastin Santy is looking into making a choice.

1. The user interface libraries -  chalk, color, console, figlet, inquirer, cli-table and spinner - are used for user interface. They are deeply embedded in all js files in lib/ directory.

1. What is the preferred way of specifying the module exports? Are we following the preferred way? In `lib/help.js`, the crux of the work is done on the module.exports line. Is there a better way?

1. Debug messages sent to log manager by [Winston logger](https://github.com/winstonjs/winston). Caporal already has winston embedded in it.

1. Lines 36-65 of [index.js](https://github.com/AutolabJS/autolabcli/blob/master/index.js) can be cleaned up using a <string,call-back-fn> map.

1. Configuration file to be maintained separately. Username and password can be part of the configuration file too. Default configuration file to exist for the installation. User defined parameters can override the values of the default configuration file.

1. JS coding style examples. [caporal](https://github.com/mattallty/Caporal.js/tree/master/lib), [commander](https://github.com/tj/commander.js/blob/master/index.js)


