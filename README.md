# Custom Template for LifterLMS #
**Contributors:** [pratikchaskar](https://profiles.wordpress.org/pratikchaskar/)
**Tags:** lifterlms, course, page-buider, beaver builder, elementor, visual composer  
**Requires at least:** 4.4  
**Requires PHP:** 5.3  
**Tested up to:** 7.2  
**Stable tag:** 1.0.7  
**License:** GPLv2 or later  
**License URI:** https://www.gnu.org/licenses/gpl-2.0.html  

The selected custom template will replace default LifterLMS course template for non-enrolled students.

## Description ##

This plugin will help you replace default LifterLMS course template for non-enrolled students with a custom template. You can design the custom template with any page builder of your choice.

Convert the default LifterLMS course template that appears for non enrolled students into a custom designed, sales or landing page.

## Installation ##

1. Upload `custom-template-lifterlms.zip` to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress

## Here is how this plugin works: ##
1. Install & Active the Plugin
2. Add a new Custom Template from the menu that would appear under LifterLMS Menu
3. Added Custom Templates will appear in the admin area of all individual courses
4. Select the template for individual course
5. The default LifterLMS template for that individual course will be replaced with the custom template selected in previous step

This plugin currently works best with the <a href="https://wpastra.com/?utm_source=wp-org&utm_medium=readme&utm_campaign=custom-templates-lifterlms">Astra Theme</a>.

## Changelog ##

### 1.0.7 ###
- Improvement: Compatibility with WordPress 7.2.
- Fix: A course or membership could lose its assigned custom template when it was updated outside the edit screen (for example with Quick Edit, the REST API or WP-CLI).
- Fix: An empty `course_template` custom field was added to posts, pages and other content whenever they were saved.

### 1.0.6 ###
- Fix: Updated Readme file.

### 1.0.5 ###
- Improvement: Added compatibility to WordPress 6.1

### 1.0.4 ###
- Fix: Code updated according to coding standard.

### 1.0.3 ###
* Improvement: Compatibility with latest WordPress PHP_CodeSniffer rules

### 1.0.2 ###
* Updated plugin name.
* New: Support added for Membership.
* New: Help meta box added in Custom template post.

### 1.0.1 ###
* Support for the Thrive Architect for building the custom course templates.
* Improvement: Load WP Bakery Page Builder's custom CSS along with Astra Theme's CSS instead of Astra Pro's CSS to have wider support.

### 1.0.0 ###
* Initial Release
