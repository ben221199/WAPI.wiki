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