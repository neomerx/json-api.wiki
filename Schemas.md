A ```Schema``` is a class that inherits ```SchemaProvider``` and provides information on how an arbitrary resource object(s) (class, Model, etc) should be converted to JSON API format. It gives
- Information about resource attributes.
- Information about resource relationships to other resources.
- Resource id, JSON API type and URL.
- Conversion settings (e.g. if ```self``` and ```related``` URLs should be shown, if meta information should be shown, if relationships should be shown as URLs, etc).
- Information what relationships should be placed to [included section](http://jsonapi.org/format/#document-structure-compound-documents) for each resource type independently.
- Relationship pagination links.

Sample ```Schema```

```php
class SiteSchema extends SchemaProvider
{
    protected $resourceType = 'sites';
    protected $baseSelfUrl  = 'http://example.com/sites';

    public function getId($site)
    {
        /** @var Site $site */
        return $site->siteId;
    }

    public function getAttributes($site)
    {
        /** @var Site $site */
        return [
            'name' => $site->name,
        ];
    }

    public function getRelationships($site)
    {
        /** @var Site $site */
        return [
            'posts' => [self::DATA => $site->posts],
        ];
    }
}
```

A schema typically defines
- a resource base ```self``` URL in ```$baseSelfUrl```
- a resource JSON API type in ```$resourceType```
- a resource id in ```getId``` method
- resource attributes in ```getAttributes``` and relationships in ```getRelationships```

Additionally default [include paths](http://jsonapi.org/format/#fetching-includes) could be set in ```getIncludePaths``` method. By default resources will not be placed to [included section](http://jsonapi.org/format/#document-structure-compound-documents). However you can change this behaviour by defining

```php
public function getIncludePaths()
{
    return [
        'posts',
        'posts.author',
        'posts.comments',
    ];
}
```

```getIncludePaths``` uses dot as nested relationships separator.

>Note: default include paths defined in ```Schema``` could be overwritten with include paths defined in ```EncodingParametersInterface```. This feature allows users to specify desired include paths in HTTP requests. For additional information see [Parsing API Parameters](Parsing-API-Parameters) section.

### Dynamic base 'self' URL

A base ```self``` URL could be made dynamic with overriding ```getBaseSelfUrl``` method. For instance it could be used for composing URLs based on server host name or other environment variables.
  
```php
class SiteSchema extends SchemaProvider
{
    ...

    protected $baseSelfUrl = '/sites/';
    
    protected function getBaseSelfUrl($resource)
    {
        return Request::getSchemeAndHttpHost() . $this->baseSelfUrl;
    }
    
    ...
}
```

### Show/Hide 'self' and 'related' URLs in relationships

```self``` and ```related``` URLs could be shown/hidden for each relationship individually with ```self::SHOW_SELF``` and ```self::SHOW_RELATED``` parameters

```php
class SiteSchema extends SchemaProvider
{
    ...

    public function getRelationships($site)
    {
        /** @var Site $site */
        return [
            ...
            'posts' => [
                self::DATA         => $site->posts,
                self::SHOW_SELF    => true,
                self::SHOW_RELATED => true
            ],
            ...
        ];
    }
    
    ...
}
```

### Show pagination links in relationships

Pagination links could be added to relationships

```php
class SiteSchema extends SchemaProvider
{
    ...

    public function getRelationships($site)
    {
        /** @var Site $site */
        return [
            ...
            'posts' => [
                self::DATA       => $site->posts,
                self::PAGINATION => [
                    Link::FIRST => new Link('/first')
                ]
            ],
            ...
        ];
    }
    
    ...
}
```

Apart from ```Link::FIRST``` any keys could be use including the following
- ```Link::LAST```
- ```Link::PREV```
- ```Link::NEXT```

### Resource meta information

A ```getMeta``` method should be added to Schema in order to add support for resource meta information.

```php
class PostSchema extends SchemaProvider
{
    ...
    public function getMeta($post)
    {
        /** @var Post $post */
        return [
            ...
        ];
    }
    ...
}
```

