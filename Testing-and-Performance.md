## Testing

``` bash
$ phpunit
```
## Performance Test

[Sample application](https://github.com/neomerx/json-api/tree/master/sample) includes performance test. It can be run with default parameters

```
$ php sample.php -t
```

or with execution time measurement and specified number of iterations

```
$ time php sample.php -t=10000
```

The following command could be used for performance profiling with [blackfire.io](https://blackfire.io/)

```
$ blackfire --slot <slot number here> --samples 1 run php -d assert.active=0 sample.php -t=100
```

Are you in a mood to optimize performance? You can start from this [performance baseline profile](https://blackfire.io/profiles/282e16f3-9201-4ff5-ab91-ed9a7fe90434/graph).
