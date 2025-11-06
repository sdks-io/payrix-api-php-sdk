# Tax Form Enablements

```php
$taxFormEnablementsController = $client->getTaxFormEnablementsController();
```

## Class Name

`TaxFormEnablementsController`

## Methods

* [Get Tax Form Enablements Id](../../doc/controllers/tax-form-enablements.md#get-tax-form-enablements-id)
* [Delete Tax Form Enablements Id](../../doc/controllers/tax-form-enablements.md#delete-tax-form-enablements-id)
* [Get Tax Form Enablements](../../doc/controllers/tax-form-enablements.md#get-tax-form-enablements)
* [Post Tax Form Enablements](../../doc/controllers/tax-form-enablements.md#post-tax-form-enablements)


# Get Tax Form Enablements Id

Returns the details of a specific Tax Form Enablement configuration using its unique identifier.

```php
function getTaxFormEnablementsId(string $id, ?string $requestToken = null): TaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The ID of this Tax Form Enablements record. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |

## Response Type

[`TaxFormEnablementsResponseResult`](../../doc/models/tax-form-enablements-response-result.md)

## Example Usage

```php
$id = 't1_tfe_67ea5cb2c4be3c25dbc1zz0';

$requestToken = '20250423-yourmerchant-refunds-001';

$result = $taxFormEnablementsController->getTaxFormEnablementsId(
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
        "id": "t1_tdr_67ea5cb2c4be3c25dbc1zz0",
        "created": "2025-03-31 05:13:22.8143",
        "modified": "2025-03-31 05:13:22.9880",
        "creator": "t1_log_6705400bf224a9c0b4ee098",
        "modifier": "t1_log_6705400bf224a9c0b4ee098",
        "entity": "t1_ent_681238635755abf676f300f",
        "type": "1099k",
        "enablementDate": "2025-07-27 11:54:19",
        "org": "t1_org_00b2ac11ed8bed97fb80000",
        "inactive": 0,
        "frozen": 0,
        "deleted": "2025-04-30 12:00:09",
        "deleter": "t1_log_6705400bf224a9c0b4ee098"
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


# Delete Tax Form Enablements Id

Disable a specific Tax Form Enablement by ID.

```php
function deleteTaxFormEnablementsId(string $id, ?string $requestToken = null): TaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | The ID of this Tax Form Enablements. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |

## Response Type

[`TaxFormEnablementsResponseResult`](../../doc/models/tax-form-enablements-response-result.md)

## Example Usage

```php
$id = 't1_tfe_67ea5cb2c4be3c25dbc1zz0';

$requestToken = '20250423-yourmerchant-refunds-001';

$result = $taxFormEnablementsController->deleteTaxFormEnablementsId(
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
        "id": "t1_tdr_67ea5cb2c4be3c25dbc1zz0",
        "created": "2025-03-31 05:13:22.8143",
        "modified": "2025-03-31 05:13:22.9880",
        "creator": "t1_log_6705400bf224a9c0b4ee098",
        "modifier": "t1_log_6705400bf224a9c0b4ee098",
        "entity": "t1_ent_681238635755abf676f300f",
        "type": "1099k",
        "enablementDate": "2025-07-27 11:54:19",
        "org": "t1_org_00b2ac11ed8bed97fb80000",
        "inactive": 0,
        "frozen": 0,
        "deleted": "2025-04-30 12:00:09",
        "deleter": "t1_log_6705400bf224a9c0b4ee098"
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


# Get Tax Form Enablements

Returns a paginated list of Tax Form Enablements.

```php
function getTaxFormEnablements(
    ?string $requestToken = null,
    ?string $search = null,
    ?string $totals = null,
    ?int $pageNumber = null,
    ?int $pageLimit = null
): TaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |
| `search` | `?string` | Header, Optional | Set this header to filter or sort the list of resources that the method returns.<br>See [Searches](page:welcome#searches) for detailed information and examples on how to use search header. |
| `totals` | `?string` | Header, Optional | To configure a request to return a total for all instances of a field in a result set,  use the totals header in the format `totals={operator}[]={key}`.  This will calculate the desired total and return it in the `details > totals` object of the response.  For instance, if you want to sum the `total` field of all transactions,  you would use the `sum` operator. The response will include the result set,  along with the calculated total in the `details` section. See [Collection Operators](page:welcome#collection-operators) for detailed information and examples on how to use totals header. |
| `pageNumber` | `?int` | Query, Optional | Set this path parameter to request a specific page of records.<br>For example, set `?page[number]=2` to retrieve the second page of records for this request. |
| `pageLimit` | `?int` | Query, Optional | Set this path parameter to request up to a specific amount of records. By default 30 records are retrieved per page. The maximum limit that can be set is 100.<br>For example, set `?page[limit]=50` to retrieve up to 50 records for this request. |

## Response Type

[`TaxFormEnablementsResponseResult`](../../doc/models/tax-form-enablements-response-result.md)

## Example Usage

```php
$requestToken = '20250423-yourmerchant-refunds-001';

$search = 'created[greater]=2025-01-01';

$totals = 'count[]=id';

$pageNumber = Liquid error: Value cannot be null. (Parameter 'key');

$pageLimit = Liquid error: Value cannot be null. (Parameter 'key');

$result = $taxFormEnablementsController->getTaxFormEnablements(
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
        "id": "t1_tdr_67ea5cb2c4be3c25dbc1zz0",
        "created": "2025-03-31 05:13:22.8143",
        "modified": "2025-03-31 05:13:22.9880",
        "creator": "t1_log_6705400bf224a9c0b4ee098",
        "modifier": "t1_log_6705400bf224a9c0b4ee098",
        "entity": "t1_ent_681238635755abf676f300f",
        "type": "1099k",
        "enablementDate": "2025-07-27 11:54:19",
        "org": "t1_org_00b2ac11ed8bed97fb80000",
        "inactive": 0,
        "frozen": 0,
        "deleted": "2025-04-30 12:00:09",
        "deleter": "t1_log_6705400bf224a9c0b4ee098"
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


# Post Tax Form Enablements

Enable tax form for an entity

```php
function postTaxFormEnablements(
    TaxFormEnablementsPostRequest $body,
    ?string $requestToken = null
): TaxFormEnablementsResponseResult
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`TaxFormEnablementsPostRequest`](../../doc/models/tax-form-enablements-post-request.md) | Body, Required | Create a new Tax Form Enablements to activate the TaxForm service for an entity. |
| `requestToken` | `?string` | Header, Optional | A custom, one-time identifier for any API request (GET, PUT, POST, or DELETE). Blocks future requests with the same token for 48 hours, ensuring only the first request is processed. Valid values can contain 1-100 alphanumeric and special characters. See <a href="/apis/payrix/dev-int-guide/references/request-tokens" target="_blank">Request Tokens</a>  for more information. |

## Response Type

[`TaxFormEnablementsResponseResult`](../../doc/models/tax-form-enablements-response-result.md)

## Example Usage

```php
$body = TaxFormEnablementsPostRequestBuilder::init(
    't1_ent_5a1pf5a1234531155a12345'
)->build();

$requestToken = '20250423-yourmerchant-refunds-001';

$result = $taxFormEnablementsController->postTaxFormEnablements(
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
        "id": "t1_tdr_67ea5cb2c4be3c25dbc1zz0",
        "created": "2025-03-31 05:13:22.8143",
        "modified": "2025-03-31 05:13:22.9880",
        "creator": "t1_log_6705400bf224a9c0b4ee098",
        "modifier": "t1_log_6705400bf224a9c0b4ee098",
        "entity": "t1_ent_681238635755abf676f300f",
        "type": "1099k",
        "enablementDate": "2025-07-27 11:54:19",
        "org": "t1_org_00b2ac11ed8bed97fb80000",
        "inactive": 0,
        "frozen": 0,
        "deleted": "2025-04-30 12:00:09",
        "deleter": "t1_log_6705400bf224a9c0b4ee098"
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

