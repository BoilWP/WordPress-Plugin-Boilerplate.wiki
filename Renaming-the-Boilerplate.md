> Until a boilerplate generator has been created, you will have to manually change a number of things to label it as your own plugin.

As you can see from the list below, the header of the main plugin needs to be adjusted to your details and the plugin's details.

Simply rename the values of each header field to start.

 * Plugin Name: WordPress Plugin Boilerplate
 * Plugin URI: http://www.yourdomain.here/plugin-name/
 * Description: Write a short description about what your plugin does here and replace titles and urls were needed.
 * Version: 1.0.0
 * Author: Your Name / Your Company Name
 * Author URI: http://www.yourdomain.here
 * Author Email: your_email@address.here
 * Requires at least: 3.8
 * Tested up to: 3.8.1
 * Text Domain: plugin_name
 * Domain Path: /languages/
 * Network: false
 * @package Plugin_Name
 * @author Your Name / Your Company Name

Once that is done, you will need to rename the following that is placed around the boilerplate with your plugin name.

* Plugin Name
* Plugin_Name
* plugin_name
* plugin-name-
* plugin-name
* local_plugin_name

You will also notice that most of the file names are like the following:

* plugin_name.php - main file
* includes/plugin-name-function.php
* includes/admin/class-plugin-name-admin.php

Simply rename those also with your plugin name. Make sure that they are all written correctly.

Once you have completed the renaming process you can start to add the main feature of your plugin.