
# Orgs VAS Tax Form Enablements Put Request

## Structure

`OrgsVASTaxFormEnablementsPutRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `org` | `?string` | Optional | The identifier of the Org (group) that OrgsVASTaxFormEnablements is associated to. | getOrg(): ?string | setOrg(?string org): void |
| `type` | `string` | Required, Constant | This field contains the default tax form type that will be applied to automatic enrollments for merchants within the specified group for the Tax Forms Value Added Service.<br><br><details><br><summary>Valid Values</summary><br>- `1099k` - **1099k**<br></details><br>**Value**: `'1099k'`<br> | getType(): string | setType(string type): void |

## Example (as JSON)

```json
{
  "org": "t1_org_680bfd2cea2729081810000",
  "type": "1099k",
  "inactive": 0,
  "frozen": 0
}
```

