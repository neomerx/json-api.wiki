According to [JSON API Links Specification](http://jsonapi.org/format/#document-links) link is an object that might be an URL string or an object with meta information. Examples of both are shown below

```json
"links": {
    "self": "http://example.com/articles/1",
    "related": {
        "href": "http://example.com/articles/1/comments",
        "meta": {
            "count": 10
        }
    }
}
```

Links could be added to various parts of JSON API Document e.g. top level, resources, relationships, included resources (many samples could be found in the [specification](http://jsonapi.org/format/)).

Class `Link` supports both representations as an URL string and as an object. That's the `Link` constructor declaration

```php
/**
 * @param string            $subHref
 * @param array|object|null $meta
 * @param bool              $treatAsHref If $subHref is a full URL and must 
 *                                       not be concatenated with other URLs.
 */
public function __construct($subHref, $meta = null, $treatAsHref = false)
```

If `$meta` is set to anything other than `null` the link will be shown as an object and as string otherwise.

Typically `$subHref` is specified as a part URL like `/authors/` and will be automatically merged with other parts e.g. prefixes, paths to resources, resource identifies, etc. One of the most common uses is configuring global URL prefix with `EncoderOptions` which will be added to all links.

However you might want to avoid such behaviour and show URLs without any prefixing. In order to to that you need to set `$treatAsHref` to `true`. For instance if you add the following link array to document top level with URL prefix set to `http://example.com`

```php
use Neomerx\JsonApi\Document\Link;

$links = [
    Link::SELF  => new Link('/people/'),
    Link::FIRST => new Link('http://other-domain.com/people?first', null, true),
];
```

it will be shown as

```json
{
    ...
    "links": {
        "self":  "http://example.com/people/",
        "first": "http://other-domain.com/people?first"
    }
    ...
}
```

As you can see `Link` has some predefined constants. Here is the full list
- `SELF`
- `RELATED`
- `FIRST`
- `LAST`
- `NEXT`
- `PREV`
- `ABOUT`

You are not limited to these constants and can use any valid json string values as link keys.

Also you don't have to use `Link` but `LinkInterface` could be used instead if you need custom behaviour such as usage application specific objects within its methods.
