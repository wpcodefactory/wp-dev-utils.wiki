# setup() method
Setup the plugin from outside with the `setup()` method.
```php
$plugin->setup( array(
	'file_path'         => __FILE__, // Plugin file path.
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
Conveniently add action links to the WordPress plugins page with the `add_action_links()` method.
```php
<?php
namespace My_Plugin_Namespace;

use WPFactory\WP_Dev_Utils\WP_Plugin_Base;

if ( ! class_exists( 'My_Plugin_Namespace\Plugin' ) ) {

	class Plugin extends WP_Plugin_Base {
		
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

	}

}
```