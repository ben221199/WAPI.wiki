# Ack:

```xml
<ack/>
```

| Attribute | Description |
| -- | -- |
| `class` | `message`, `receipt`, `?` |
| `from` | Receiving **from** this JID. |
| `id` | Stanza ID |
| `participant` | Participant of group |
| `t` | Time (epoch) |
| `to` | Sending **to** this JID. |
| `type` | `delivery`, `read` |

## Send:

_TODO_

## Receive:

```xml
<ack from="otherJID@s.whatsapp.net" class="receipt" type="read" id="123"/>
```

# Chat State:

```xml
<chatstate/>
```

| Attribute | Description |
| -- | -- |
| `from` | Receiving **from** this JID. |
| `to` | Sending **to** this JID. |

| Child | Description |
| -- | -- |
| `<active/>` | User is actively participating in the chat session. |
| `<composing/>` | User is composing a message. |
| `<gone/>` | User has effectively ended their participation in the chat session. |
| `<inactive/>` | User has not been actively participating in the chat session. |
| `<paused/>` | User had been composing but now has stopped. |

## Send:

```xml
<chatstate to="otherJID@s.whatsapp.net"><composing/></chatstate>
<chatstate to="otherJID@s.whatsapp.net"><paused/></chatstate>
```

## Receive:

```xml
<chatstate from="otherJID@s.whatsapp.net"><composing/></chatstate>
<chatstate from="otherJID@s.whatsapp.net"><paused/></chatstate>
```
# Failure:

```xml
<failure/>
```

| Attribute | Description |
| -- | -- |
| `location` | Datacenter location of connection |
| `reason` | Reason of failure |

## Receive:

```xml
<failure reason="401" location="nao"/>
```

# Inbound:

```xml
<ib/>
```

# Info/Query:

```xml
<iq/>
```


## Get server properties:

#### Request:

```xml
<iq id="123" type="get" xmlns="w" to="s.whatsapp.net">
	<props/>
</iq>
```

## Ping:

#### Request:

```xml
<iq id="123" xmlns="w:p" type="get" to="s.whatsapp.net">
	<ping/>
</iq>
```
### Response:

...

## Pong:

#### Request:

```xml
<iq to="s.whatsapp.net" id="123" type="result">
	<ping/>
</iq>
```

### Response:

...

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

# Message

```xml
<message/>
```

## Receive:

```xml
<message from="otherJID@s.whatsapp.net" type="text" id="123" t="1623854590" notify="Name of User">
	<enc v="2" type="msg">{{encryptedProtobuf}}</enc>
</message>
```

# Presence

```xml
<presence/>
```

| Attribute | Description |
| -- | -- |
| `from` | Receiving **from** this JID. |
| `name` | Some nickname (?) |
| `last` | Last online time (epoch) |
| `to` | Sending **to** this JID. |

| `type` attribute | Description |
| -- | -- |
| `active` | Active (as long as connected) |
| `available` | Available |
| `subscribe` | Subscribe (as long as connected) |
| `unavailable` | Unavailable |
| `unsubscribe` | Unsubscribe |

## Send:

```xml
<presence type="available"/>
<presence to="otherJID@s.whatsapp.net" type="subscribe"/>
<presence to="otherJID@s.whatsapp.net" type="unsubscribe"/>
```

## Receive:

```xml
<presence from="otherJID@s.whatsapp.net"/>
<presence from="otherJID@s.whatsapp.net" type="unavailable" last="1623849759"/>
```

# Success:

```xml
<success/>
```

| Attribute | Description |
| -- | -- |
| `abprops` | ? |
| `creation` | Time of account creation (epoch) |
| `location` | Datacenter location of connection |
| `props` | ? |
| `t` | Time of account login (epoch) |

## Receive:

```xml
<success t="162385119" props="26" location="nao" abprops="0" creation="162211362"/>
```