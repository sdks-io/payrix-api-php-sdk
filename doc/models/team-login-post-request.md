
# Team Login Post Request

## Structure

`TeamLoginPostRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `login` | `string` | Required | The Login that owns this resource. | getLogin(): string | setLogin(string login): void |
| `team` | string\|[TeamsPostRequest](../../doc/models/teams-post-request.md) | Required | This is a container for any-of cases. | getTeam(): | setTeam( team): void |
| `create` | [`?int(CreateEnum)`](../../doc/models/create-enum.md) | Optional | Create rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `CreateEnum::NONE`<br> | getCreate(): ?int | setCreate(?int create): void |
| `read` | [`?int(TeamLoginReadEnum)`](../../doc/models/team-login-read-enum.md) | Optional | Read rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `TeamLoginReadEnum::NONE`<br> | getRead(): ?int | setRead(?int read): void |
| `update` | [`?int(UpdateEnum)`](../../doc/models/update-enum.md) | Optional | Update rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `UpdateEnum::NONE`<br> | getUpdate(): ?int | setUpdate(?int update): void |
| `delete` | [`?int(DeleteEnum)`](../../doc/models/delete-enum.md) | Optional | Delete rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `DeleteEnum::NONE`<br> | getDelete(): ?int | setDelete(?int delete): void |
| `reference` | [`?int(ReferenceEnum)`](../../doc/models/reference-enum.md) | Optional | Reference use rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `ReferenceEnum::NONE`<br> | getReference(): ?int | setReference(?int reference): void |
| `teamAdmin` | [`?int(TeamAdminEnum)`](../../doc/models/team-admin-enum.md) | Optional | Team administration rights for this Login on this Team.<br><br><details><br><summary>Valid Values</summary><br>- `0` - **None**<br>- `1` - **Allow**<br></details><br>**Default**: `TeamAdminEnum::NONE`<br> | getTeamAdmin(): ?int | setTeamAdmin(?int teamAdmin): void |

## Example (as JSON)

```json
{
  "login": "t1_log_6802c54cba888f6abfd88cc",
  "team": "t1_tem_6621af6c10f4a29427a2d35",
  "create": 0,
  "read": 0,
  "update": 0,
  "delete": 0,
  "reference": 0,
  "teamAdmin": 0
}
```

