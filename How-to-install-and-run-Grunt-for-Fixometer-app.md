* Firstly, install [Node.js](https://nodejs.org/en/). By default node.js will install npm.

* To learn about [npm](https://docs.npmjs.com/getting-started/what-is-npm).

* To learn about [Grunt](https://gruntjs.com/)

<u>**In command line interface:**</u>
* Now install and update the npm to latest version by using following command.<br>
      1. npm install<br>
      2. npm install npm@latest -g <br>
      3. npm -v  //to check the version of npm <br>

* Following are the commands to install and save grunt through npm.<br>
      1. npm install -g grunt-cli <br>
      2. npm install -g grunt <br>
      3. npm install grunt --save-dev <br>
      4. npm grunt-contrib-jshint --save-dev <br>

* All these files are installed globally, so any project can use them. <br>
  example- C:/Program Files/node.js > npm install <br>

* Now change the path to your project path.<br>
  example- C:/vhosts/fixometer.test > npm install

<u>**In Gitbash Terminal:**</u>
* After all the above steps, close and open the gitbash terminal(if opened already) so that it would pickup all the updated files.

* To check whether grunt is working or not in our project path, follow the command below.<br>
      1. $grunt   //if it shows as Running "watch" task, it means its installed and working.

* So whenever we make changes to base.js file in fixometer project, save the file in editor and run the following commands in gitbash terminal.<br>
      1. c:/vhosts/fixometer.test -  $ grunt concat:dist && grunt uglify

* **grunt concat:dist** - This concat command is used to concat all the .js files into single .js file.
* **grunt uglify** -  This uglify command is used to compress the .js file.

* Thus the above two commands means that they combine and compress the .js file in order to decrease the download time of the project. 





      