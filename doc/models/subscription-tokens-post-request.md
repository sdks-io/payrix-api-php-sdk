
# Subscription Tokens Post Request

## Structure

`SubscriptionTokensPostRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `subscription` | string\|[SubscriptionsPostRequest](../../doc/models/subscriptions-post-request.md) | Required | This is a container for any-of cases. | getSubscription(): | setSubscription( subscription): void |
| `token` | string\|[TokenPostRequest](../../doc/models/token-post-request.md) | Required | This is a container for any-of cases. | getToken(): | setToken( token): void |
| `inactive` | [`?int(InactiveEnum)`](../../doc/models/inactive-enum.md) | Optional | Whether this resource is marked as inactive.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **Active**<br>- `1` - **Inactive**<br></details><br>**Default**: `InactiveEnum::ACTIVE`<br> | getInactive(): ?int | setInactive(?int inactive): void |
| `frozen` | [`?int(FrozenEnum)`](../../doc/models/frozen-enum.md) | Optional | Whether this resource is marked as frozen.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **Not Frozen**<br>- `1` - **Frozen**<br></details><br>**Default**: `FrozenEnum::NOTFROZEN`<br> | getFrozen(): ?int | setFrozen(?int frozen): void |

## Example (as JSON)

```json
{
  "subscription": "p1_sbn_5a1ef5e556583e67e5d55a2",
  "token": "ae1abb3aaa18e4c374ca83fa75a7fff6",
  "inactive": 0,
  "frozen": 0
}
```

