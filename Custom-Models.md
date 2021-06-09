Notes from a call to discuss supporting custom models, participants:
- Nathan Zimmerman (azavea)
- Jon Healy (sparkgeo)
- Rob Emmanuele (microsoft)

## The Problem
The current stac-fastapi library doesn't provide enough flexibility for end-users to build around their own STAC types.  This is quite problematic as STAC is very customizable and extensible by design, and different users will desire to use the same backend to serve different flavors of STAC items (ex. Landsat8 vs Sentinel1).  Several issues and pull requests have already been opened to this end:
- https://github.com/stac-utils/stac-fastapi/issues/58
- https://github.com/stac-utils/stac-fastapi/issues/121
- https://github.com/stac-utils/stac-fastapi/pull/134

Stac-fastapi currently uses pydantic (via [stac-pydantic](https://github.com/stac-utils/stac-pydantic) to define these data models.  Pydantic itself has many different levers for configuring how a model is (de)serialized within the context of a FastAPI route and multiple places for these levers to be applied, which brings up several more issues:
- https://github.com/stac-utils/stac-fastapi/issues/122
- https://github.com/stac-utils/stac-fastapi/issues/123

Stac-pydantic additionally has all sorts of issues itself because inheritance isn't a good pattern for representing STAC types in a flexible way which compounds the problem.

## The Solution
Don't use stac-pydantic for defining STAC types or for passing data between the [API layer](https://github.com/stac-utils/stac-fastapi/blob/master/stac_fastapi/api/stac_fastapi/api/app.py#L32-L239) and the [backend client](https://github.com/stac-utils/stac-fastapi/blob/master/stac_fastapi/types/stac_fastapi/types/core.py#L109-L237).  This will do several things:
- The backend client is only responsible for fetching data from the underlying datastore while the API layer transparently forwards what it is given to the caller.  The backend client is NOT responsible for formatting the data in a way that the API layer can understand, which turns model customization into a problem solved by the backend and NOT by the API.  Those who build new backends should keep this in mind as they structure their code.
- The (de)serialization problem mentioned above goes away entirely because we won't be using pydantic as an interface between backend/API.
- The API will be much faster, pydantic adds some overhead and STAC items can get very heavy.

But pydantic won't be removed entirely, there are a few places it still adds value:
- Request validation.  All of the STAC endpoints which include query parameters or a request body are relatively static and easy to represent with pydantic, and doing so brings about a beneficial user experience because of FastAPI's integration with pydantic.  We will not use pydantic for request validation of transactions endpoints.
- We can give users the ability to use pydantic models for automatic OpenAPI docs generation by exposing the route-level `response_class` kwarg.
- We can give users the option to validate API responses with pydantic by exposing the route-level `response_model` kwarg, but this would not be the default behavior.

An important thing we lose by moving away from pydantic is at-runtime response validation but we think this is easily replaced by using [stac-validator](https://github.com/sparkgeo/stac-validator) before ingesting items them into the datastore.  Stac-validator works with JSON schema which seems to be a more sustainable approach considering the STAC spec ships JSON schema with each release.  The onus will still be on the user to ensure that the backend is serving valid STAC through the API, which is also easily validated with stac-validator or through integration tests using [pystac-client](https://github.com/stac-utils/pystac-client).

### Code Changes
Functionally this actually doesn't require too many code changes outside of the sqlalchemy backend which will have to be refactored.  It requires:
1. Replace stac-pydantic in the request/response signatures of `stac_fastapi.types.core.BaseCoreClient` methods with build in types (ex. `Dict[str, Any]`).
2. Rip out `_create_request_model` (https://github.com/stac-utils/stac-fastapi/blob/8d51f6db0d8679dba966e7e61712a2b58e242267/stac_fastapi/api/stac_fastapi/api/app.py#L95-L96), it will no longer be needed.
3. Small refactor to how the API layer passes data to the backend for transaction endpoints and bulk transaction extension (https://github.com/stac-utils/stac-fastapi/blob/8d51f6db0d8679dba966e7e61712a2b58e242267/stac_fastapi/api/stac_fastapi/api/routes.py#L29-L35).
4. Break up route registration into individual components, making it easier to customize a single endpoint and expose route-level kwargs to the caller (https://github.com/stac-utils/stac-fastapi/blob/master/stac_fastapi/api/stac_fastapi/api/app.py#L78-L184).

Refactoring the sqlalchemy backend should be a good way to verify if these changes are working as intended.

