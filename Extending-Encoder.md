This package is designed to be highly modular. Package parts are connected to each other with `interfaces` so you can easily replace those parts with your implementations.
 
Let's illustrate the approach by example. Suppose your schema returns an object with a subclass of the expected class.

```php
class PostSchema extends SchemaProvider
{
    ...

    public function getRelationships($post)
    {
        return [
            'author' => [
                // will not return an Author object but
                // AuthorProxy which extends Author
                self::DATA => $post->getAuthor() 
            ]
        ];
    }
    
    ...
}
```

For this case there is a quick fix (below) however let's see how `Container` class could be extended

```php
// quick fix
$encoder = Encoder::instance([
    Author::class       => AuthorSchema::class,
    AuthorProxy::class  => AuthorSchema::class,
]);
```

### Main steps

- Inherit `Container` and override required method (`getResourceType` in our case)
- Inherit `SchemaFactory` and override `createContainer` method
- Inherit `Encoder` and override `getFactories` method where `$schemaFactory` should return the new schema factory instance

### Implementation

```php
use \Doctrine\Common\Util\ClassUtils;

class YourContainer extends Container
{
    protected function getResourceType($resource)
    {
        return ClassUtils::getRealClass(get_class($resource));
    }
}

class YourSchemaFactory extends SchemaFactory
{
    public function createContainer(array $providers = [])
    {
        return new YourContainer($this, $providers);
    }
}

class YourEncoder extends Encoder
{
    protected static function getFactories()
    {
        list(
            , // $schemaFactory
            $documentFactory,
            $parserFactory,
            $handlerFactory,
            $parameterFactory
        ) = parent::getFactories();
        
        $schemaFactory = new YourSchemaFactory();
        
        return [
            $schemaFactory,
            $documentFactory,
            $parserFactory,
            $handlerFactory,
            $parameterFactory
        ];
    }
}
```

This topic is based on [#40](https://github.com/neomerx/json-api/issues/40).