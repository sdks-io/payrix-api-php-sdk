# Orgs VA Stax Form Enablements

```php
$orgsVAStaxFormEnablementsController = $client->getOrgsVAStaxFormEnablementsController();
```

## Class Name

`OrgsVAStaxFormEnablementsController`

## Methods

* [Get Orgs VAS Tax Form Enablements Id](../../doc/controllers/orgs-va-stax-form-enablements.md#get-orgs-vas-tax-form-enablements-id)
* [Put Orgs VAS Tax Form Enablements Id](../../doc/controllers/orgs-va-stax-form-enablements.md#put-orgs-vas-tax-form-enablements-id)
* [Delete Orgs VAS Tax Form Enablements Id](../../doc/controllers/orgs-va-stax-form-enablements.md#delete-orgs-vas-tax-form-enablements-id)
* [Get Orgs VAS Tax Form Enablements](../../doc/controllers/orgs-va-stax-form-enablements.md#get-orgs-vas-tax-form-enablements)
* [Post Orgs VAS Tax Form Enablements](../../doc/controllers/orgs-va-stax-form-enablements.md#post-orgs-vas-tax-form-enablements)


# Get Orgs VAS Tax Form Enablements Id

Returns the details of a specific Orgs Tax Form Enablement configuration for an Org.

```php
function getOrgsVASTaxFormEnablementsId(
    string $orgId,
    string $id,
    ?string $requestToken = null
): OrgsVASTaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgId` | `string` | Template, Required | The Org ID this tax form enablement belongs to. |
| `id` | `string` | Template, Required | The ID of this OrgsVASTaxFormEnablements. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |

## Response Type

[`OrgsVASTaxFormEnablementsResponseResult`](../../doc/models/orgs-vas-tax-form-enablements-response-result.md)

## Example Usage

```php
$orgId = 't1_org_680bfd2cea2729081810000';

$id = 't1_ovt_67a18bcde1a1b2ec3d9c9az';

$requestToken = '20250423-yourmerchant-refunds-001';

$result = $orgsVASTaxFormEnablementsController->getOrgsVASTaxFormEnablementsId(
    $orgId,
    $id,
    $requestToken
);
```

## Example Response *(as JSON)*

```json
{
  "response": {
    "data": [
      {
        "id": "t1_ovt_67a18bcde1a1b2ec3d9c9az",
        "created": "2025-07-31 08:42:16.7318",
        "modified": "2025-07-31 08:42:16.7318",
        "creator": "t1_log_0092b50e8812b18e41d511s",
        "modifier": "t1_log_0092b50e8812b18e41d511s",
        "org": "t1_org_680bfd2cea2729081810000",
        "type": "1099k",
        "inactive": 0,
        "frozen": 0
      }
    ],
    "details": {
      "requestId": "1",
      "totals": [],
      "page": {
        "current": 1,
        "last": 1,
        "hasMore": false
      }
    },
    "errors": []
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error | [`ErrorFourHundredException`](../../doc/models/error-four-hundred-exception.md) |


# Put Orgs VAS Tax Form Enablements Id

Update Orgs VAS Tax Form Enablements.

```php
function putOrgsVASTaxFormEnablementsId(
    string $orgId,
    string $id,
    OrgsVASTaxFormEnablementsPutRequest $body
): OrgsVASTaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgId` | `string` | Template, Required | The Org ID this tax form enablement belongs to. |
| `id` | `string` | Template, Required | The ID of this OrgsVASTaxFormEnablements. |
| `body` | [`OrgsVASTaxFormEnablementsPutRequest`](../../doc/models/orgs-vas-tax-form-enablements-put-request.md) | Body, Required | Request payload for updating Tax Form for an Org. |

## Response Type

[`OrgsVASTaxFormEnablementsResponseResult`](../../doc/models/orgs-vas-tax-form-enablements-response-result.md)

## Example Usage

```php
$orgId = 't1_org_680bfd2cea2729081810000';

$id = 't1_ovt_67ffd50aa5b2855bcd59e00';

$body = OrgsVASTaxFormEnablementsPutRequestBuilder::init()
    ->org('t1_org_680bfd2cea2729081810000')
    ->build();

$result = $orgsVASTaxFormEnablementsController->putOrgsVASTaxFormEnablementsId(
    $orgId,
    $id,
    $body
);
```

## Example Response *(as JSON)*

```json
{
  "response": {
    "data": [
      {
        "id": "t1_ovt_67a18bcde1a1b2ec3d9c9az",
        "created": "2025-07-31 08:42:16.7318",
        "modified": "2025-07-31 08:42:16.7318",
        "creator": "t1_log_0092b50e8812b18e41d511s",
        "modifier": "t1_log_0092b50e8812b18e41d511s",
        "org": "t1_org_680bfd2cea2729081810000",
        "type": "1099k",
        "inactive": 0,
        "frozen": 0
      }
    ],
    "details": {
      "requestId": "1",
      "totals": [],
      "page": {
        "current": 1,
        "last": 1,
        "hasMore": false
      }
    },
    "errors": []
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error | [`ErrorFourHundredException`](../../doc/models/error-four-hundred-exception.md) |


# Delete Orgs VAS Tax Form Enablements Id

Delete Tax form for an Org by ID.

```php
function deleteOrgsVASTaxFormEnablementsId(string $orgId, string $id): OrgsVASTaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgId` | `string` | Template, Required | The Org ID this tax form enablement belongs to. |
| `id` | `string` | Template, Required | The ID of this Orgs VAS Tax Form Enablements. |

## Response Type

[`OrgsVASTaxFormEnablementsResponseResult`](../../doc/models/orgs-vas-tax-form-enablements-response-result.md)

## Example Usage

```php
$orgId = 't1_org_680bfd2cea2729081810000';

$id = 't1_ovt_67ffd50aa5b2855bcd59e00';

$result = $orgsVASTaxFormEnablementsController->deleteOrgsVASTaxFormEnablementsId(
    $orgId,
    $id
);
```

## Example Response *(as JSON)*

```json
{
  "response": {
    "data": [
      {
        "id": "t1_ovt_67a18bcde1a1b2ec3d9c9az",
        "created": "2025-07-31 08:42:16.7318",
        "modified": "2025-07-31 08:42:16.7318",
        "creator": "t1_log_0092b50e8812b18e41d511s",
        "modifier": "t1_log_0092b50e8812b18e41d511s",
        "org": "t1_org_680bfd2cea2729081810000",
        "type": "1099k",
        "inactive": 0,
        "frozen": 0
      }
    ],
    "details": {
      "requestId": "1",
      "totals": [],
      "page": {
        "current": 1,
        "last": 1,
        "hasMore": false
      }
    },
    "errors": []
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error | [`ErrorFourHundredException`](../../doc/models/error-four-hundred-exception.md) |


# Get Orgs VAS Tax Form Enablements

Returns a paginated list of Orgs Tax Form Enablements associated with a specific Org ID.

```php
function getOrgsVASTaxFormEnablements(
    string $orgId,
    ?string $requestToken = null,
    ?string $search = null,
    ?string $totals = null,
    ?int $pageNumber = null,
    ?int $pageLimit = null
): OrgsVASTaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgId` | `string` | Template, Required | The Org ID this tax form enablement belongs to. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |
| `search` | `?string` | Header, Optional | Set this header to filter or sort the list of resources that the method returns.<br>See [Searches](page:welcome#searches) for detailed information and examples on how to use search header. |
| `totals` | `?string` | Header, Optional | To configure a request to return a total for all instances of a field in a result set,  use the totals header in the format `totals={operator}[]={key}`.  This will calculate the desired total and return it in the `details > totals` object of the response.  For instance, if you want to sum the `total` field of all transactions,  you would use the `sum` operator. The response will include the result set,  along with the calculated total in the `details` section. See [Collection Operators](page:welcome#collection-operators) for detailed information and examples on how to use totals header. |
| `pageNumber` | `?int` | Query, Optional | Set this path parameter to request a specific page of records.<br>For example, set `?page[number]=2` to retrieve the second page of records for this request. |
| `pageLimit` | `?int` | Query, Optional | Set this path parameter to request up to a specific amount of records. By default 30 records are retrieved per page. The maximum limit that can be set is 100.<br>For example, set `?page[limit]=50` to retrieve up to 50 records for this request. |

## Response Type

[`OrgsVASTaxFormEnablementsResponseResult`](../../doc/models/orgs-vas-tax-form-enablements-response-result.md)

## Example Usage

```php
$orgId = 't1_org_680bfd2cea2729081810000';

$requestToken = '20250423-yourmerchant-refunds-001';

$search = 'created[greater]=2025-01-01';

$totals = 'count[]=id';

$pageNumber = Liquid error: Value cannot be null. (Parameter 'key');

$pageLimit = Liquid error: Value cannot be null. (Parameter 'key');

$result = $orgsVASTaxFormEnablementsController->getOrgsVASTaxFormEnablements(
    $orgId,
    $requestToken,
    $search,
    $totals,
    $pageNumber,
    $pageLimit
);
```

## Example Response *(as JSON)*

```json
{
  "response": {
    "data": [
      {
        "id": "t1_ovt_67a18bcde1a1b2ec3d9c9az",
        "created": "2025-07-31 08:42:16.7318",
        "modified": "2025-07-31 08:42:16.7318",
        "creator": "t1_log_0092b50e8812b18e41d511s",
        "modifier": "t1_log_0092b50e8812b18e41d511s",
        "org": "t1_org_680bfd2cea2729081810000",
        "type": "1099k",
        "inactive": 0,
        "frozen": 0
      }
    ],
    "details": {
      "requestId": "1",
      "totals": [],
      "page": {
        "current": 1,
        "last": 1,
        "hasMore": false
      }
    },
    "errors": []
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error | [`ErrorFourHundredException`](../../doc/models/error-four-hundred-exception.md) |


# Post Orgs VAS Tax Form Enablements

Creates a new Orgs Tax Form Enablement for a specific Org. This allows you to assign rule groups and enable Tax Form decisioning across Merchants under the Org.

```php
function postOrgsVASTaxFormEnablements(
    string $orgId,
    OrgsVASTaxFormEnablementsPostRequest $body,
    ?string $requestToken = null
): OrgsVASTaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgId` | `string` | Template, Required | The Org ID this tax form enablement belongs to. |
| `body` | [`OrgsVASTaxFormEnablementsPostRequest`](../../doc/models/orgs-vas-tax-form-enablements-post-request.md) | Body, Required | Request payload for enabling Tax Form for an Org. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |

## Response Type

[`OrgsVASTaxFormEnablementsResponseResult`](../../doc/models/orgs-vas-tax-form-enablements-response-result.md)

## Example Usage

```php
$orgId = 't1_org_680bfd2cea2729081810000';

$body = OrgsVASTaxFormEnablementsPostRequestBuilder::init(
    't1_org_680bfd2cea2729081810000'
)->build();

$requestToken = '20250423-yourmerchant-refunds-001';

$result = $orgsVASTaxFormEnablementsController->postOrgsVASTaxFormEnablements(
    $orgId,
    $body,
    $requestToken
);
```

## Example Response *(as JSON)*

```json
{
  "response": {
    "data": [
      {
        "id": "t1_ovt_67a18bcde1a1b2ec3d9c9az",
        "created": "2025-07-31 08:42:16.7318",
        "modified": "2025-07-31 08:42:16.7318",
        "creator": "t1_log_0092b50e8812b18e41d511s",
        "modifier": "t1_log_0092b50e8812b18e41d511s",
        "org": "t1_org_680bfd2cea2729081810000",
        "type": "1099k",
        "inactive": 0,
        "frozen": 0
      }
    ],
    "details": {
      "requestId": "1",
      "totals": [],
      "page": {
        "current": 1,
        "last": 1,
        "hasMore": false
      }
    },
    "errors": []
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Error | [`ErrorFourHundredException`](../../doc/models/error-four-hundred-exception.md) |

