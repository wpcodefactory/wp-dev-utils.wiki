Load classes dynamically with the `Class_Factory` class.

The most interesting feature of this class is to load the class you need in the most convenient way possible. All in all, it will check if there is a priority class to be loaded based on the namespace, so instead of loading class A, it will load class B.

Let's suppose a very common scenario of having a free version and a pro version of a plugin. Sometimes it's usual to have a class on Pro version that is almost exactly the same as the free version but with more code or features, and even so, both of them are loaded simultaneously.  

If `Class_Factory` was properly set in the setup method with:
```php
'class_factory' => array(
	'base_namespace'      => __NAMESPACE__,
	'priority_namespaces' => array( __NAMESPACE__ . '\\' . 'Pro' )
),
```

Let's suppose you want to use the class `Custom_Namespace\My_Class` on the free version of your plugin, and on the Pro version you would like to use the class `Custom_Namespace\Pro\My_Class`.

The 

