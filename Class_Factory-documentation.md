Load classes dynamically with the `Class_Factory` class.

The most interesting feature of this class is to load the classes you need in the most convenient way possible.

If `Class_Factory` was properly set in the setup method with:
```php
'class_factory' => array(
	'base_namespace'      => __NAMESPACE__,
	'priority_namespaces' => array( __NAMESPACE__ . '\\' . 'Pro' )
),
```

Let's suppose you want to use the class `Custom_Namespace\My_Class` on the free version of your plugin, and on the Pro version you would like to use the class `Custom_Namespace\Pro\My_Class`.

The 

