### To 0.7.0 from 0.6.6

- Homegrown HTTP interfaces (e.g. `CurrentRequestInterface`) were replaced with [PSR-7](http://www.php-fig.org/psr/psr-7/) (`\Psr\Http\Message\ServerRequestInterface` particularly). See [#109](https://github.com/neomerx/json-api/issues/109) for details. Small changes on your side will be required if you use HTTP part from this package (`ParameterParser`, `CodecMatcher`, `ParametersChecker` and etc).
- Class for HTTP `Response` creation (`Responses`) was significantly refactored. Now it provides full variety of JSON API responses and has a few abstract method which allows integrate it with any framework/application. For more [see here](https://github.com/neomerx/json-api/wiki/Parsing-API-Parameters#http-responses) and [here](https://github.com/neomerx/json-api/issues/111).
- Error handling was improved. `RendererContainerInterface` and `RendererInterface`. New class `JsonApiException` and `ErrorCollection` were added. For more [see](https://github.com/neomerx/json-api/issues/110).
- PSR-3 logging was added. For usage sample [see](https://github.com/neomerx/json-api/issues/112).
- `CodecMatcherInterface::findDecoder` was renamed to `CodecMatcherInterface::matchDecoder`.

### To 0.6.5 from 0.6.4

Field `$selfSubUrl` in `Schema` has become optional. By default it is constructed as
```php
    $this->selfSubUrl = '/' . $this->resourceType . '/';
```

If you specify `$selfSubUrl` it will be checked that it starts and ends with `/`. Thus for performance reasons it is recommended to not set `$selfSubUrl` (unless it is different from default value).

### To 0.6.0 from 0.5.X

#### Links, Meta, API Version

Passing Links, Meta and JSON API version information via `Encoder` parameters have been deprecated and removed from the code. They should be passed via `with...` methods e.g.

```php
$encoder
    ->withLinks($links)
    ->withMeta($docMeta)
    ->withJsonApiVersion($versionMeta)
    ->encodeData(...);
```

#### Schema Relationships

A new parameter `array[] $includeRelationships` was added to method `Schema::getRelationships`. The parameter contains a list of relationship names which will be included to output result as full resources (attributes and relationships). It could be used for more optimal data fetch requests to database. For example if a model `Comment` contains field `author_id` and `$includeRelationships` do not contain `author` an `Author` instance with empty attributes could be returned. It eliminates necessity to make request(s) to database for such cases.

The new parameter should be added to existing `Schemas`

```php
class CommentSchema extends SchemaProvider
{
    ...

    public function getRelationships($comment, array $includeRelationships)
    {
        ...
    }
    
    ...
}
```

#### Schema Links

Fields `$isShowSelf` (default `true`) and `$isShowSelfInIncluded` (default `false`) were replaced with methods `getResourceLinks` and `getIncludedResourceLinks` (default implementation below). If you have not changed `$isShowSelf` and `$isShowSelfInIncluded` you do not need to make any changes in your code. 
```php
public function getResourceLinks($resource)
{
    $links = [
        LinkInterface::SELF => $this->getSelfSubLink($resource),
    ];

    return $links;
}

public function getIncludedResourceLinks($resource)
{
    return [];
}
```
