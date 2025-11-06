
# Tax Form Enablements Post Request

## Structure

`TaxFormEnablementsPostRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `entity` | `string` | Required | The identifier of the Entity that is enabled for tax forms. | getEntity(): string | setEntity(string entity): void |
| `type` | `string` | Required, Constant | The tax document type.<br><br><details><br><summary>Valid Values</summary><br>- `1099k` - **1099k Tax Document**<br></details><br>**Value**: `'1099k'`<br> | getType(): string | setType(string type): void |

## Example (as JSON)

```json
{
  "entity": "t1_ent_5a1pf5a1234531155a12345",
  "type": "1099k",
  "org": "t1_org_5a1pf5a1234531155a12345",
  "inactive": 0,
  "frozen": 0
}
```

