## (Gulpfile.js)[https://github.com/ChrisWinters/includes/tree/master/gulpfile.js]

Includes uses Gulp to import plugin assets (Bootstrap 4), bump version numbers, and to build translation strings.


### Requirements

* ``` node -v ```
* ``` npm -v ```
* ``` gulp -v ```


#### Install Local Dependencies

* ``` cd includes ```
* ``` npm install ```


#### Get Assets

* ``` gulp assets ``` Copy required Bootstrap 4 to assets/css/bootstrap4


### Custom SCSS & Variables

* [``` assets/css/_custom-styling.scss ```](https://github.com/ChrisWinters/includes/blob/master/assets/css/_custom-styling.scss) Add custom styling to the project
* [``` assets/css/_custom-variables.scss ```](https://github.com/ChrisWinters/includes/blob/master/assets/css/_custom-variables.scss) Set custom variables for the project
* [``` assets/css/style.scss ```](https://github.com/ChrisWinters/includes/blob/master/assets/css/style.scss) Required project imports, stripdown Bootstrap 4


### Commands

* ``` gulp assets ``` Copy npm bootstrap4 to assets/css
* ``` gulp style ``` Compile style.css and style.min.css
* ``` gulp bump ``` Increase version numbers across files
* ``` gulp translate ``` Compile the [``` lang/includes.pot ```](https://github.com/ChrisWinters/includes/blob/master/lang/includes.pot) language file

**Note:** The "bump" command requires a manual update to the [README.md](https://github.com/ChrisWinters/includes/blob/master/README.md#changelog) file. Under the Changelog section, remove the periods from the version number in the github url to the changelog. Example: CHANGELOG.md#1.0.0 becomes CHANGELOG.md#100 - The [CHANGELOG.md](https://github.com/ChrisWinters/includes/blob/master/CHANGELOG.md) file should reflect version changes, the [README.md](https://github.com/ChrisWinters/includes/blob/master/README.md#changelog) file links to the Changelog. 


#### Generated Stylesheets

* [``` assets/css/style.min.css ```](https://github.com/ChrisWinters/includes/blob/master/assets/css/style.min.css) Project stylesheet
* [``` assets/css/style.css ```](https://github.com/ChrisWinters/includes/blob/master/assets/css/style.css) Used for debugging


**Note:** The class [``` inc/classes/class-plugin-admin.php ```](https://github.com/ChrisWinters/includes/blob/master/inc/classes/class-plugin-admin.php#L141) within the method ``` enqueue() ``` contains the WordPress function to enqueue the stylesheet within the plugin admin area.
