[![Example usage preview](https://github.com/webmandesign/custom-css-class-select/raw/master/example.png)](https://raw.githubusercontent.com/webmandesign/custom-css-class-select/master/example.png)

In this example we want to use the script in Twenty Seventeen theme and parse the CSS code we put into **Appearance &rarr; Customize &rarr; Additional CSS**. Before you proceed, make sure you are using Beaver Beaver version 2.1.4 or newer.

---

## 1. Theme setup

First we need to copy downloaded `custom-css-class-select.php` file into our theme. Let's copy the file into `WordPress_installation_path/wp-content/themes/twentyseventeen/inc/` folder.

Now that the file is located in the theme, we need to load the functionality. Open the `WordPress_installation_path/wp-content/themes/twentyseventeen/functions.php` file and add this code to the end of the file:

```php
/**
 * Enabling Beaver Builder CSS class selector from "Additional CSS" code.
 */

	// Loading the functionality file.
	require_once 'inc/custom-css-class-select.php';

	// Add custom CSS classes to Beaver Builder dropdown selector.
	add_filter( 'fl_builder_field_js_config', 'Custom_CSS_Class_Select::set_class_options', 10, 3 );

	// Pass the "Additional CSS" content into our script.
	add_filter( 'Custom_CSS_Class_Select/get_classes_array/css_code', 'wp_get_custom_css' );

	// Flush the custom CSS classes selector cache when "Additional CSS" field (customizer) is saved.
	add_action( 'customize_save_after', 'Custom_CSS_Class_Select::cache_flush' );
```

Our theme is set up and we can use proceed with declaring our custom CSS classes.

---

## 2. Declaring custom CSS classes

Navigate to **Appearance &rarr; Customize &rarr; Additional CSS**. Here we can write custom CSS code and declare our custom CSS classes for Beaver Builder's dropdown selector.

A custom CSS class is declared using `[custom_class /]` "shortcode" inside our CSS. Let's don't forget to write the shortcode in a CSS comment as otherwise it would invalidate our CSS code. For each custom CSS class we set up `class`, `label` and `scope` shortcode attributes.

We are declaring these CSS classes:
* `text-color-red` class will be a global CSS class selectable for all Beaver Builder modules, labeled "Red text", and will apply red color on containing text.
* `column-shadow` class will be only selectable when editing a Beaver Builder column, will be labeled "Column shadow", and will apply a box shadow and some padding on a column content area.

Here is our example CSS code with CSS class declarations we are adding to "Additional CSS" field:

```css
/**
 * Red color text.
 *
 * Applies red color on text.
 *
 * Beaver Builder class declaration:
 * =================================
 * [custom_class
 *   class="text-color-red"
 *   label="Red text"
 *   scope="global"
 *   /]
 */

	.text-color-red {
		color: red;
	}



/**
 * Column box shadow.
 *
 * Applies box shadow on column.
 *
 * Beaver Builder class declaration:
 * =================================
 * [custom_class
 *   class="column-shadow"
 *   label="Column shadow"
 *   scope="col"
 *   /]
 */

	.column-shadow > .fl-col-content {
		padding: 12%;
		box-shadow: 0 1em 3em rgba(0,0,0,.25);
	}
```

Once we save the customizer settings, the script will enable Beaver Builder CSS class dropdown selector with CSS classes we've just declared.

---

## 3. Using declared CSS classes in Beaver Builder

Now we do not need to remember the CSS class names we've styled in **Appearance &rarr; Customize &rarr; Additional CSS**. We can simply select them from a dropdown selector when editing content with Beaver Builder! :)

To try the selector, add a **"Text Editor"** module to your Beaver Builder layout. When **"Text Editor"** module settings form appears on the screen, click the _"Advanced"_ tab and scroll down to set the _"CSS class"_ field. You will notice a dropdown selector below the input field. Go ahead and select our "Red text" class from the dropdown selector. Our custom `text-color-red` CSS class will be added into the input field above.

As expected, we do not see our second, "Column shadow" (`column-shadow`), class in the dropdown. Remember, we have allowed it to be selectable when editing a Beaver Builder column only. Go ahead and try to edit a column of your Beaver Builder layout. No you can see both of our classes in the dropdown selector: a globally applied "Red text" and also column-specific "Column shadow" class.

---

That's all. Hope this example was helpful and will get you started creating something awesome :)
