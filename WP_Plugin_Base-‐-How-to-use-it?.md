# Step 1
Extend the `WP_Plugin_Base` class from your main plugin class, override the `init()` method and put your code there. Example:

```php
namespace My_Plugin_Namespace;
use WPFactory\WP_Dev_Utils\WP_Plugin_Base;

if ( ! class_exists( 'My_Plugin_Namespace\Plugin' ) ) {
	class Plugin extends WP_Plugin_Base {		
		public function init() {
			parent::init();
			// Put your code here.
		}
	}
}
```
# Step 2
Get the plugin with the `get_instance()` static method, run the `setup()` and then the `init()` method. Example:

```php
namespace My_Plugin_Namespace;

// Initializes the plugin.
function initialize_plugin(){
	// Loads Composer.
	require_once plugin_dir_path( __FILE__ ) . 'vendor/autoload.php';
	
	// Gets the plugin.
	$plugin = \My_Plugin_Namespace\Plugin::get_instance();
	
	// Setups the plugin.
	$plugin->setup( array(
		'file_path'         => __FILE__, // Plugin file path.
		'hpos_compatibility'=> 'ignore', // compatible | incompatible | ignore.
		'versioning'        => array(
			'version'      => '1.0.0',
			'version_meta' => 'my_plugin_prefix_version',
		),
		'localization'      => array(
			'action_hook'   => 'plugins_loaded',
			'domain'        => 'my-plugin-domain',
			'relative_path' => 'langs',
		),
		'plugin_dependency' => array(
			array(
				'plugin_path'   => 'woocommerce/woocommerce.php', // Path to the plugin file relative to the plugins directory. Ex:plugin-irectory/plugin-file.php.
				'plugin_name'   => 'WooCommerce',
				'plugin_status' => 'enabled', // enabled | disabled.
				'error_notice'  => '<strong>{dependent_plugin_name}</strong> depends on <strong>{required_plugin_name}</strong> plugin <strong>required_plugin_status}</strong>.',
				'error_actions' => array( 'show_error_notice' ), // Possible values: show_error_notice, disable_dependent_plugin.
			),
		)
	) );
	
	// Initializes the plugin.
	if ( $plugin->plugin_requirements_passed() ) {
		$plugin->init();
	}
}

// Initializes the plugin on specific WordPress Hooks.
add_action( 'plugins_loaded', __NAMESPACE__ . '\\initialize_plugin' );
register_activation_hook( __FILE__, __NAMESPACE__ . '\\initialize_plugin' );
register_deactivation_hook( __FILE__, __NAMESPACE__ . '\\initialize_plugin' );
```

# Installation
Set your `composer.json` like this:

```json
{
  "repositories": [    
    {
      "type": "vcs",
      "url": "https://github.com/wpcodefactory/wp-dev-utils"
    }
  ],
  "require": {   
    "wpfactory/wp-dev-utils": "dev-main"
  },
  "config": {
    "preferred-install": "dist"
  }
}
