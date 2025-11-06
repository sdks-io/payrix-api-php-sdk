
# Divisions Post Request

## Structure

`DivisionsPostRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `login` | `string` | Required | The Login that owns this resource. | getLogin(): string | setLogin(string login): void |
| `name` | `string` | Required | The name of the division, which may be used for some white-label purposes. | getName(): string | setName(string name): void |
| `email` | `?string` | Optional | The white-labeled outgoing email for all automated emails generated throughout this division. | getEmail(): ?string | setEmail(?string email): void |
| `changeManagementEnabled` | [`?int(ChangeManagementEnabledEnum)`](../../doc/models/change-management-enabled-enum.md) | Optional | <details><br><summary>Valid Values</summary> <br>- `0` - **Enabled.**<br>- `1` - **Disabled.**<br><br> </details><br> | getChangeManagementEnabled(): ?int | setChangeManagementEnabled(?int changeManagementEnabled): void |
| `minPasswordLength` | `?int` | Optional | Limit for password validations length. | getMinPasswordLength(): ?int | setMinPasswordLength(?int minPasswordLength): void |
| `minPasswordComplexity` | [`?int(MinPasswordComplexityEnum)`](../../doc/models/min-password-complexity-enum.md) | Optional | Complexity that the password must have. How many of this types needs to include: lowercase, uppercase, number and symbols.<br><br><details><br><summary>Valid Values</summary> <br>- `1` - **Needs to include one type**<br>- `2` - **Needs to include two type**<br><br>- `3` - **Needs to include three type**<br><br>- `4` - **Needs to include four type**<br><br> </details><br> | getMinPasswordComplexity(): ?int | setMinPasswordComplexity(?int minPasswordComplexity): void |
| `hosts` | [`?(HostsPostRequest[])`](../../doc/models/hosts-post-request.md) | Optional | - | getHosts(): ?array | setHosts(?array hosts): void |

## Example (as JSON)

```json
{
  "login": "t1_log_67e150467ee225924163f18",
  "name": "sampleDivision",
  "email": "testuse1@example.com",
  "changeManagementEnabled": 0,
  "minPasswordLength": 9,
  "minPasswordComplexity": 1,
  "hosts": [
    {
      "partition": "partition4",
      "division": "division8",
      "api": "api4",
      "portal": "portal8",
      "inactive": 0,
      "frozen": 0
    }
  ]
}
```

