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

### `grpc.aio` is not fully typed

The library has some type hints but it is not fully typed.

See https://github.com/grpc/grpc/issues/29041 for details.

In particular for us the main issue is types are not correct for `async` function stubs. Code like:

```py
            component_list = await self.api.ListComponents(
                PbComponentFilter(),
                timeout=int(DEFAULT_GRPC_CALL_TIMEOUT),
            )
```

Makes `mypy` complain with:
```
error: Incompatible types in "await" (actual type "ComponentList", expected type "Awaitable[Any]")  [misc]
```

Another (minor) issue is when trying to create a `AioRpcError()` from an existing one, `mypy` also gives an error:

```py
        except grpc.aio.AioRpcError as err:
            msg = f"Failed to list components. Microgrid API: {self.target}. Err: {err.details()}"
            raise grpc.aio.AioRpcError(
                code=err.code(),
                initial_metadata=err.initial_metadata(),
                # We need to ignore these errors for some reason, otherwise we get this
                # mypy error:
                #   Argument "trailing_metadata" to "AioRpcError" has incompatible type
                #   "tuple[_Metadatum, ...]"; expected "Metadata"
                # According to grpc.aio documentation, both should have the type
                # Metadata.
                # https://grpc.github.io/grpc/python/grpc_asyncio.html#grpc.aio.AioRpcError
                trailing_metadata=err.trailing_metadata(),  # type: ignore[arg-type]
                details=msg,
                debug_error_string=err.debug_error_string(),
            )
```

#### Current workaround

For the awaitable problem:

* `# type: ignore[misc]`: Some code is adding this ignore, but this could potentially hide other errors in the line calling the stub. On the pro side, if this gets fixed in the future `mypy` will warn us about the unused `ignore`.
* `cast(Awaitable[T], ...)`: Wrapping the stub call in a `cast()` is a more contained way to work around this issue, but if the issue is ever fixed, we won't get notified by `mypy`.

For the `AioRpcError` problem:
* `# type: ignore[arg-type]`: We just ignore the issue for this argument.

#### Possible improvement

For the awaitable problem: I don't see any.

For the `AioRpcError` problem: I think the re-building of the error is a bad thing to do and we should either stop re-building the exception and let the original exception just bubble-up, or create a custom exception and do a `raise CustomError(...) from err` to chain them.

#### Long term outlook

The issue is not extremely old, but March 2022, but also not very new. There has been work being done by Google and then frozen. It seems this is not a priority for Google to fix right now at least, and it is hard to know if it will be in the future.

### Generated code is not idiomatic Python

* It follows Google style, and it looks pretty weird in Python code (like CamelCase for functions).
* It doesn't use Python well-known types, so users need to relearn some concepts (like enums).
* It is very dynamic, most attributes are not really attributes but just generated at runtime, so inspecting the generated code is virtually impossible, is not meant for humans.
* No type information is produced natively, instead `.pyi` files are generated through an external project: https://github.com/nipunn1313/mypy-protobuf. This project seems very lively, and I don't think it is going away, but this has the bad side effect of removing pressure from Google to produce properly typed code.
* No automatic generation of `__init__.py` files. This means we need to maintain them ourselves, and we already saw quite a few obscure errors in the past due to this, that took some non-trivial time to figure out and fix.
* Special wrapped types don't use Python's `None`
* Timestamp/duration types don't use Python's built-in `datetime` module

#### Current workaround

None.

#### Possible improvement

None.

#### Long term outlook

I don't see this changing in the long term.