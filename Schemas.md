A `Schema` is a class that inherits `BaseSchema` and provides information on how an arbitrary resource object(s) (class, Model, etc) should be converted to JSON API format. It gives
- Information about resource attributes.
- Information about resource relationships to other resources.
- Resource id, JSON API type and URL.
- Conversion settings (e.g. if `self` and `related` URLs should be shown, if meta information should be shown, if relationships should be shown as URLs, etc).
- Information what relationships should be placed to [included section](http://jsonapi.org/format/#document-compound-documents) for each resource type independently.
- Relationship pagination links.

Sample `Schema`

```php
class SiteSchema extends BaseSchema
{
    protected $resourceType = 'sites';
    
    // OPTIONAL (by default constructed as '/' . $resourceType . '/')
    protected $selfSubUrl   = '/sites';

    public function getId($site): ?string
    {
        /** @var Site $site */
        return $site->siteId;
    }

    public function getAttributes($site, array $fieldKeysFilter = null): ?array
    {
        /** @var Site $site */
        return [
            'name' => $site->name,
        ];
    }

    public function getRelationships($site, bool $isPrimary, array $includeList): ?array
    {
        /** @var Site $site */
        return [
            'posts' => [self::DATA => $site->posts],
        ];
    }
}
```

A schema typically defines
- a resource JSON API type in `$resourceType`
- a resource base `self` sub-URL in `$selfSubUrl`. This parameter is *OPTIONAL*. Full URLs will be formed with [EncoderOptions](https://github.com/neomerx/json-api/wiki#encoderoptions)
- a resource identifier in `getId` method
- resource attributes in `getAttributes` and relationships in `getRelationships`

Parameter `$fieldKeysFilter` in method `getAttributes` will indicate if some of the fields will be filtered out on a later stage so you can optimize attributes returned.
Parameter `$includeRelationships` in method `getRelationships` could be used for data fetch optimization and will contains a list of relationship names which will be included to output result as full resources (attributes and relationships). It could be used for more optimal data requests to database. Which is especially true if [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) models are used. For example if a model `Comment` contains field `author_id` and `$includeRelationships` do not contain `author` an `Author` instance with any attributes could be returned. It eliminates necessity to make request(s) to database for such cases. Also lightweight models and schemes could be added if usage of full models is undesirable. Such an approach is demonstrated in [this test](https://github.com/neomerx/json-api/tree/develop/tests/Extensions/Issue81).

Additionally default [include paths](http://jsonapi.org/format/#fetching-includes) could be set in `getIncludePaths` method. By default resources will not be placed to [included section](http://jsonapi.org/format/#document-compound-documents). However you can change this behaviour by defining

```php
public function getIncludePaths(): array
{
    return [
        'posts',
        'posts.author',
        'posts.comments',
    ];
}
```

`getIncludePaths` uses dot as nested relationships separator.

>Note: default include paths defined in `Schema` could be overwritten with include paths defined in `EncodingParametersInterface`. This feature allows users to specify desired include paths in HTTP requests. For additional information see [Parsing API Parameters](Parsing-API-Parameters) section.

>Note: as resources in a relationship might have different types the following logic for include paths applies. If no include paths in `EncodingParameters` are specified then default include paths for those types will be used. If paths in `EncodingParameters` are specified then those paths will be applied to all resources in the relationship. In both cases if a resource do not have a path specified it will be skipped and not cause any errors. 

### Show/Hide 'self' and 'related' URLs in Relationships

`self` and `related` URLs could be shown/hidden for each relationship individually with `self::SHOW_SELF` and `self::SHOW_RELATED` parameters

```php
class SiteSchema extends BaseSchema
{
    ...

    public function getRelationships($site, bool $isPrimary, array $includeList): ?array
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

An example below shows `self` and `related` links in `relationships`

```json
{
    "data": {
        "type": "sites",
        "id": "1",
        "attributes": { ... },
        "relationships": {
            "posts": {
                "data": { "type": "posts", "id": "321" },
                "links": {
                    "self": "http://example.com/sites/1/relationships/posts",
                    "related": "http://example.com/sites/1/posts"
                }
            }
        }
        ...
    }
}
```

### Data and Meta Closures in Relationships

It is possible to wrap the values returned for the `data` and `meta` members of a relationship in a `Closure`.
This is useful where calculating the return values would involve expensive operations, e.g. database queries 
for has-many relationships. For example:

```php
class SiteSchema extends BaseSchema
{
    ...

    public function getRelationships($site, bool $isPrimary, array $includeList): ?array
    {
        /** @var Site $site */
        return [
            ...
            'posts' => [
                self::DATA => function () use ($site) {
					return $site->posts()->all();
                },
                self::META => function () use ($site) {
					return [
						'total' => $site->posts()->count(),
					];
                },
            ],
            ...
        ];
    }
    
    ...
}
```

In the above example, the database queries required to retrieve the related `post` objects for the `data`, and the query for the `total` in the `meta`, would only be incurred if the `posts` relationship is definitely being
included by the encoder.

### Change `self` URL Format

By default resource's `self` URL is composed as

```php
$this->selfSubUrl . '/' . $this->getId($resource)
```

This behaviour could be changed with overriding `Schema`'s method `getSelfSubLink`.

```php
public function getSelfSubLink($resource): LinkInterface
{
    // That's default implementation. You can change URL here.
    return $this->createLink($this->getSelfSubUrl($resource));
}
```

### Show Links in Relationships

Links could be added to relationships with `self::LINKS` key

```php
use Neomerx\JsonApi\Document\Link;
use Neomerx\JsonApi\Schema\BaseSchema;

class SiteSchema extends BaseSchema
{
    ...

    public function getRelationships($site, bool $isPrimary, array $includeList): ?array
    {
        /** @var Site $site */
        return [
            ...
            'posts' => [
                self::DATA  => $site->posts,
                self::LINKS => [
                    Link::FIRST => new Link('/first')
                ]
            ],
            ...
        ];
    }
    
    ...
}
```

Links could be defined with absolute URLs (e.g. `http://example.com/sites/first`) or relative sub URLs (e.g. `/first`). For more information see [Links](Links).

Default links (e.g. `related`) can also be overriden here with a customized `Link`.

### Show Links Related to a Resource

Links (standard or custom) related to resource (sample custom link below)

```json
{
    "data": 
    {
        "type": "someType",
        "id"  : "123",
        "attributes": {
            "name": "some value"
        },
        "links": {
            "custom-link": "..." 
        }
    }
}
```

could be configured with overriding the following `Schema` methods

```php
use Neomerx\JsonApi\Contracts\Document\LinkInterface;
use Neomerx\JsonApi\Schema\BaseSchema;

class SiteSchema extends BaseSchema
{
    ...

    /**
     * Get links related to resource.
     *
     * @param mixed $resource
     *
     * @return array Array key is link name and value is LinkInterface.
     */
    public function getResourceLinks($resource): array
    {
        // This is default implementation
        // Shown for illustration purposes only    
        $links = [
            LinkInterface::SELF => $this->getSelfSubLink($resource),
        ];
    
        return $links;
    }

    /**
     * Get links related to resource when it is in 'included' section.
     *
     * @param mixed $resource
     *
     * @return array Array key is link name and value is LinkInterface.
     */
    public function getIncludedResourceLinks($resource): array;
    {
        ...
    }

    ...
}
```

By default `self` link is shown for 

### Show/Hide 'data'

According to [specification for relationships](http://jsonapi.org/format/#document-resource-object-relationships) such members as `links`, `meta` or `data` might be hidden however at least one of them must be shown. This package allows you to hide and show each of them individually. Visibility of `data` member could be set with `self::SHOW_DATA` which by default set to `true` if `self::DATA` is provided and `false` otherwise.

### Relationship Aliases

The specification [says](http://jsonapi.org/format/#fetching-includes)

> A server may choose to expose a deeply nested relationship such as `comments.author` as a direct relationship with an alias such as `comment-authors`. This would allow a client to request `/articles/1?include=comment-authors` instead of `/articles/1?include=comments.author`. By abstracting the nested relationship with an alias, the server can still provide full linkage in compound documents without including potentially unwanted intermediate resources.

Relationship aliases are naturally supported just as other relationships.

If a developer wants the relationships to be loaded conditionally then such support should be added to `Schema` with sensible defaults and configured before passing the schema to `Encoder`. For instance,

```php
use Neomerx\JsonApi\Contracts\Schema\SchemaFactoryInterface;
use Neomerx\JsonApi\Encoder\Encoder;

$schemaClosure = function (SchemaFactoryInterface $factory) uses (...) {
    $schema = new CommentSchema($factory, ..., ..., ...);
    return $schema;
};

$encoder = Encoder::instance([
    Author::class  => AuthorSchema::class,
    Comment::class => $schemaClosure,
]);
```

### Meta Information

[Meta information](http://jsonapi.org/format/#document-meta) for resources could be added to various places such as resource itself, its relationships objects, individual relationships, etc. The following json document illustrates those places

```json
{
    "meta": {"here": "document meta"},
    "data":{
        "type":"posts",
        "id":"1",
        "attributes":{
        },
        "relationships":{
            "author":{
                "data":{
                    "type":"people",
                    "id":"9",
                    "meta": {"here": "linkage meta"}
                },
                "meta": {"here": "relationship meta"}
            },
            "meta": {"here": "relationships meta"}
        },
        "meta": {"here": "resource meta"}
    },
    "included":[
        {
            ...
        }
    ]
}
```

Document meta could be added with [Encoder methods](https://github.com/neomerx/json-api/wiki#encode) which accept `$meta` as a parameter.

Linkage meta could be added with overriding `getLinkageMeta($resource)` method of a `Schema`.

Relationships meta could be added with overriding `getRelationshipsPrimaryMeta($resource)` (will be used when resource is primary) and `getRelationshipsInclusionMeta($resource)` (will be used when resource is included) methods of a `Schema`.

Resource meta could be added with overriding `getPrimaryMeta($resource)` (will be used when resource is primary) and `getInclusionMeta($resource)` (will be used when resource is included) methods of a `Schema`.

A resource is called *primary* when within top-level `data` section. Resource is called *included* when within [included resources](http://jsonapi.org/format/#document-compound-documents).
