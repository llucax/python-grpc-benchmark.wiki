# Home

## Issues with protobuf/grpcio

### `xxx_pb2` has no member `yyy`

`pylint` can't deal with the generated files correctly, ending up in bogus "'xxx_pb2' has no memeber 'yyy'" errors when doing `import xxx_pb2; xxx_pb2.yyy`.

See https://github.com/pylint-dev/pylint/issues/6281 for details.

#### Current workaround

Right now we are disabling this check each time we import, but it is forcing us to do this style of imports:

```py
# pylint: disable=no-name-in-module
from frequenz.api.common.v1.metrics.metric_sample_pb2 import Metric as PBMetric
...

# pylint: enable=no-name-in-module
```

We can't do `from frequenz.api.common.v1.metrics import metric_sample_pb2` because if we do so, then we need to add the `disable` comment each time we want to use any symbol from `metric_sample_pb2`.

#### Possible improvement

We can explore if this check is already done by `flake8` or `mypy`. If this is the case, we could potentially disable the `no-member` pylint check globally and that's it

#### Long term outlook

Judging from the comments in the `pylint` issue at the time of writing this, it doesn't look like this is going to be fixed.

* https://github.com/pylint-dev/pylint/issues/6281#issuecomment-1916797878:

    > We would probably add a "astroid brain" for this to work. However, this is not something we would maintain in astroid itself but would rely on a (community maintained)pylint-google plugin. I don't think any of the current maintainers or contributors are actively looking into making such a plugin.

* https://github.com/pylint-dev/pylint/issues/6281#issuecomment-1919817594

    > I think it makes sense to remove as much maintenance burden from astroid as we are already pretty low on maintainers' time.
