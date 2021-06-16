## Set presence:

#### Request:

```xml
<presence type="{type}" to="{jid}@s.whatsapp.net"/>
```

| Type | Description | Attributes |
| -- | -- | -- |
| `active` | Active (as long as connected) | _None_ |
| `unavailable` | Unavailable | _None_ |
| `available` | Available | `name` (optional) |
| `subscribe` | Subscribe (as long as connected) | `to` (required) |
| `unsubscribe` | Unsubscribe | `to` (required) |

#### Response

_None_

## Set profile picture:

#### Request:

```xml
<iq type="set" id="123" xmlns="w:profile:picture" to="{jid}@s.whatsapp.net">
	<picture type="image" id="456">{imageData}</picture>
	<picture type="preview">{previewData}</picture>
</iq>
```

#### Response:

_None_