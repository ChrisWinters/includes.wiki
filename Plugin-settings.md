In the left WP Admin area menu select the "Includes" menu, then click the "Settings" link to open plugin settings.

## Enabled interface features

* [x] Enable shortcode viewer: Uses an empty template to view/test Includes
   * Disable to use the your themes default page template view/test Includes
* [x] Enable includes shortcode field(s) on Includes post type view
   * Adds input fields to quick access the shortcode when viewing saved Includes
* [x] Enable includes shortcode field(s) on category term pages
   * Helpful if you use categories, does the same as above but on the Includes term pages

## Disabled interface features

* [ ] Enable shortcode widget - a custom widget that renders shortcodes
   * Add shortcode(s) to classic widgets. Renders shortcode content in block widgets
* [ ] Enable code editor and allow the Includes shortcode to render saved code
   * Only enable if needed (allows CSS, PHP, JavaScript, etc)

## Default disabled features

* [ ] Allow "slugs" from posts and pages to be used by the Includes shortcode
   * If used, test to ensure included content works as expected
* [ ] Allow post and page titles to render shortcodes
   * Only enable if needed, requires extra resources
* [ ] Allow menus to render shortcodes
   * Only enable if needed, requires extra resources
* [ ] Allow widgets to render shortcodes
   * Only enable if needed, requires extra resources

### PHP memory limits

The above 4 "other default disabled features" will consume more PHP memory, while minor it is still more. The more features that get enabled, the more memory that PHP will use. Some hosting providers, themes, and other plugins sometimes reach PHP memory limits when using these features. Use them sparingly.

## Plugin updates

The Includes plugin uses [YahnisElsts/plugin-update-checker](https://github.com/YahnisElsts/plugin-update-checker) to allow updates to work like any other WordPress plugin - other than it updates from GitHub instead of the official WordPress repo.

Running ``` npm run version ``` automatically populates the [updates.json](https://github.com/ChrisWinters/includes/blob/master/updates.json) file. Plugin update checker reads this file to check if an update is pending.