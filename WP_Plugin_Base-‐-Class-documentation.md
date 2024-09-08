# setup() method
Setup the plugin from outside with the `setup()` method. Usage example:
```php
$plugin->setup( array(
	'file_path'         => __FILE__, // Plugin file path.
	'hpos_compatibility' => 'ignore', // compatible | incompatible | ignore.
	'versioning'        => array(
		'version'      => '2.1.7-dev',
		'version_meta' => 'alg_wc_guest_order_tracking_version',
	),
	'localization'      => array(
		'action_hook'   => 'plugins_loaded',
		'domain'        => 'guest-order-tracking-for-woocommerce',
		'relative_path' => 'langs',
	),
	'plugin_dependency' => array(
		array(
			'plugin_path'   => 'woocommerce/woocommerce.php', // Path to the plugin file relative to the plugins directory. Ex:plugin-irectory/plugin-file.php.
			'plugin_name'   => 'WooCommerce',
			'plugin_status' => 'disabled', // enabled | disabled.
			'error_notice'  => '<strong>{dependent_plugin_name}</strong> depends on <strong>{required_plugin_name}</strong> plugin <strong>required_plugin_status}</strong>.',
			'error_actions' => array( 'show_error_notice' ), // Possible values: show_error_notice, disable_dependent_plugin.
		),
	)
) );
```
# add_action_links() method
Conveniently add action links to the WordPress plugins page with the `add_action_links()` method. Usage example:
```php
public function init() {
	parent::init();
	$this->add_action_links( array(
		array(
			'label'  => __( 'Cool test', 'guest-order-tracking-for-woocommerce' ),
			'link'   => admin_url( 'admin.php?page=wc-settings&tab=alg_wc_guest_order_tracking' ),
			'target' => '_self'
		),
	) );
}	
```
# on_plugin_activation() method
Run some code on plugin activation. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_activation( $args = null ) {
		error_log( 'on_plugin_activation' );
	}
}
```
# on_plugin_deactivation() method
Run some code on plugin deactivation. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_deactivation( $args = null ) {
		error_log( 'on_plugin_deactivation' );
	}
}
```
# on_plugin_update() method
Run some code on plugin update. Usage example:
```php
class Plugin extends WP_Plugin_Base {
	function on_plugin_update( $args = null ) {
		error_log( 'on_plugin_update' );
		error_log( print_r($args,true) );
	}
}
```