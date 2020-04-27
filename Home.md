## Includes Wiki

Things to know for those who need to know.

## Directory & File Tree

The [Directory & File Tree](https://github.com/ChrisWinters/includes/wiki/Directory-&-File-Tree) excludes [PUC](https://github.com/ChrisWinters/includes/tree/master/inc/puc) and [SDK](https://github.com/ChrisWinters/includes/tree/master/inc/sdk) vendor files.


### Tree

* ``` sudo apt-get install tree ```
* Type command ``` tree ``` to output tree



## Development

* [Gulpfile.js Developer Tasks](https://github.com/ChrisWinters/includes/wiki/Gulpfile.js-Developer-Tasks)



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
