## Brief description
Load classes dynamically, and smartly. Example. If class `My_Plugin\Pro\Class_A` exists, load it instead of `My_Plugin\Class_A`.

## Full description
Besides instantiating classes dynamically, this class allows loading classes based on priority. 

Let's suppose a very common scenario of having a free version and a pro version of a plugin. In that case, we could have a structure like this:

**Free version:** Feature A in a basic form.
```php
namespace My_Plugin;
class Feature_A{}
my-plugin\src\class-feature-a.php
```

**Pro version:** Feature A with more resources.
```php
namespace My_Plugin\Pro;
class Feature_A{}
my-plugin\src\pro\class-feature-a.php
```

Sometimes, on Pro version, both classes end up being loaded. That is not wrong, but we are losing some opportunities here. First, it's boring to manually load the `My_Plugin\Pro\Feature_A` class given we already have its free version loaded. On top of that, we're not using some cool inheritance stuff here. If there is some method from `My_Plugin\Feature_A`, it would be very interesting to use and customize it on `My_Plugin\Pro\Feature_A` by simply overriding it. 

That what `Class_Factory` is capable of doing. On the Pro version of the plugin, instead of loading `My_Plugin\Feature_A`, it will automatically load `My_Plugin\Pro\Feature_A`, due to the `Pro` namespace and to the matching class name. Now, if we simply extend the free version on the Pro class, the magic will happen. Example: 
```php
namespace My_Plugin\Pro;
class Feature_A extends My_Plugin\Feature_A {}
my-plugin\src\pro\class-feature-a.php
```

## How to use it?
It just need to be configured properly with the [setup()](https://github.com/wpcodefactory/wp-dev-utils/wiki/WP_Plugin_Base#setup) method from the `WP_Plugin_Base` class. Example:

```php
'class_factory' => array(
	'base_namespace'      => 'My_Plugin',
	'priority_namespaces' => array( 'My_Plugin\\Pro' )
),
```

And then, instead of instantiating a class like `new My_Plugin\Feature_A()`, you need to call it with `$plugin->class_factory->create( Feature_A::class )`. 

It's totally optional, you decide when it makes sense to use it or not.

