`WP_Plugin_Base` is a class designed to be extended by your main plugin class. It provides useful and convenient features for your plugin, so you no longer have to create them from scratch with every new project.

For now, this is what it offers:

* Convenient way for setting the plugin version, with a customized meta that will be responsible for detecting when the plugin updates.
* Localization parameters, such as, localization initialization hook, localization domain and relative path.
* Plugin dependency options.
* Dynamic class loading.
* HPOS compatibility parameter.
* A cacheable get_option() feature.
* A Singleton class.

# Methods
Useful methods that you should know about.

##### setup

```php
 setup( array $args = null )
```
Setups the plugin. 

### Parameters: ###

* **`file_path`** (string) - Plugin file path. Use `__FILE__` here.

* **`hpos_compatibility`** (string) - Compatibility with HPOS. Accepted values: `compatible`, `incompatible`, `ignore`.

* **`versioning`** (array)
  * **`version`** (string) - Plugin version. Used to check the current plugin version and figure out when the plugin updates.      
  * **`version_meta`** (string) - Meta used to save the plugin version.

* **`localization`** (array)
  * **`action_hook`** (string) - Hook used to initialize the plugin localization. Most probably, you should use `plugins_loaded` here. Default value: `init`.      
  * **`domain`** (string) - Domain used on the plugin localization.
  * **`relative_path`** (string) - Relative path used on the plugin localization. Default value: `langs`.

* **`class_factory`** (array) - Setups [dynamic class loading](https://github.com/wpcodefactory/wp-dev-utils/wiki/Class_Factory).
  * **`base_namespace`** (string) - Expected value: `__NAMESPACE__`.   
  * **`priority_namespaces`** (string) - Expected value: `array( __NAMESPACE__ . '\\' . 'Pro' )`.   

* **`plugin_dependency`** (array) - Setups plugin dependency.
  * (array) 
     * **`plugin_path`** (string) - Plugin path. Example: `woocommerce/woocommerce.php`.
     * **`plugin_name`** (string) - Plugin name.
     * **`plugin_status`** (string) - Plugin status. Default value: `enabled`. Possible values: `enabled`, `disabled`.
     * **`error_notice`** (string) - Relative path used on the plugin localization. Default value: `'<strong>{dependent_plugin_name}</strong> depends on <strong>{required_plugin_name}</strong> plugin <strong>required_plugin_status}</strong>.'`.
     * **`error_actions`** (array) - Actions that will run if the plugin requirement does not match. Possible values: `show_error_notice`, `disable_dependent_plugin`. Example: `array( 'show_error_notice' )`.

### Usage example ###

```php
$plugin->setup( array(
	'file_path'          => __FILE__,
	'hpos_compatibility' => 'ignore', // compatible | incompatible | ignore.
	'versioning'        => array(
		'version'      => '1.0.0',
		'version_meta' => 'my_plugin_prefix_version',
	),
	'localization'      => array(
		'action_hook'   => 'plugins_loaded',
		'domain'        => 'my-plugin-domain',
		'relative_path' => 'langs',
	),
	'class_factory' => array(
		'base_namespace'      => __NAMESPACE__,
		'priority_namespaces' => array( __NAMESPACE__ . '\\' . 'Pro' )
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
```
## `add_action_links( array $args = null )`
Conveniently add action links to the WordPress plugins page with the `add_action_links()` method. Usage example:
```php
public function init() {
	parent::init();
	$this->add_action_links( array(
		array(
			'label'  => __( 'Settings', 'woocommerce' ),
			'link'   => admin_url( 'admin.php?page=wc-settings&tab=my_plugin_prefix' ),
			'target' => '_self'
		),
	) );
}	
```
## `on_plugin_activation( array $args = null )`
Run some code on plugin activation. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_activation( $args = null ) {
		error_log( 'on_plugin_activation' );
	}
}
```
## `on_plugin_deactivation( array $args = null )`
Run some code on plugin deactivation. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_deactivation( $args = null ) {
		error_log( 'on_plugin_deactivation' );
	}
}
```
## `on_plugin_update( array $args = null )`
Run some code on plugin update. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_update( $args = null ) {
		error_log( 'on_plugin_update' );
		error_log( print_r($args,true) );
	}
}
```

# How to use it?

## Step 1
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
## Step 2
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