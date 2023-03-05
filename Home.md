## Includes Wiki

Once activated the plugin creates a custom post type, taxonomy, and shortcode all of which are called "includes."

### Shortcodes

* ``` [includes slug="post-slug"] ``` Displays post content from the Includes post type, and optionally all posts and pages
* ``` [includes code slug="post-slug"] ``` Displays code content from the Includes post type
* ``` [includes category="category-slug"] ``` Displays post content based on the category slug

#### Attributes

The ``` [includes] ``` shortcode requires either the ``` slug ```, or ``` category ``` attributes for the shortcode to function property.

**Default shortcodes**:
``` [includes slug="post-slug"] ```
``` [includes category="category-slug"] ```

**If enabled**:
``` [includes code slug="post-slug"] ```
``` [includes code category="category-slug"] ```

When the ``` category ``` attribute is used two extra attributes can be applied: ``` orderby ``` and ``` order ```.

```
**Attribute:** orderby
none | No order
ID | Order by post id
date | Order by  published date
title | Order by post title
slug | Order by post slug
rand | Randomize order
modified | Order by modified date

**Attribute:** order
desc | Descending order ( default )
asc | Ascending Order
```

## Plugin settings

In the left WP Admin area menu select the "Includes" menu, then click the "Settings" link to open plugin settings.

### Default enabled user interface features

* [x] Enable shortcode viewer: Uses an empty template to view/test Includes
* [x] Enable includes shortcode field(s) on Includes post type view
* [x] Enable includes shortcode field(s) on category term pages
* [x] Enable shortcode widget - a custom widget that renders shortcodes

### Default disabled user interface features

* [ ] Add shortcode(s) to classic widgets. Renders shortcode content in block widgets.
* [ ] Enable code editor and allow the Includes shortcode to render saved code

### Other default disabled features

* [ ] Allow "slugs" from posts and pages to be used by the Includes shortcode
* [ ] Allow post and page titles to render shortcodes
* [ ] Allow menus to render shortcodes
* [ ] Allow widgets to render shortcodes

#### PHP Memory Limits

The above 4 "other default disabled features" will consume more PHP memory, while minor it is still more. The more features that get enabled, the more memory that PHP will use. Some hosting providers, themes, and other plugins sometimes reach PHP memory limits when using these features. Use them sparingly.


## Extending

The internal only [posttype-includes.php](https://github.com/ChrisWinters/includes/blob/master/templates/posttype-includes.php) template comes with two action hooks before and after content display.  This admin area only template fires when viewing the sample-output of an Include.

* Before Content Action Hook Name: ``` includes_before_posttype_content ```
* After Cotnent Action Hook Name: ``` includes_after_posttype_content ```

**Example**
```
/**
 * Any Custom Content Before Includes Post Type Content
 */
function customprefix_before_includes_content() {
	$html  = '<div class="container">';
	$html .= '<div class="row">';

	return $html;

}//end customprefix_before_includes_content()

add_action( 'includes_before_posttype_content', 'customprefix_before_includes_content' );
```

**Example**
```
/**
 * Any Custom Content After Includes Post Type Content
 */
function customprefix_after_includes_content() {
	$html  = '</div><!-- .row -->';
	$html .= '</div><!-- .container -->';

	return $html;

}//end customprefix_after_includes_content()

add_action( 'includes_after_posttype_content', 'customprefix_after_includes_content' );
```
