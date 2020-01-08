### Init client instance

```
client = EbanqApi::Client.new
```

Some examples:

### List of all incoming messages
**options** - hash of options for request,

```
client.messages.list({page: 1, per_page: 3, order: 'subject', sort: 'asc'})

client.messages.list(search: 'test')
```

### Retrieve a message
**id** (required) - Message id

```
client.messages.show(4)
```

### Delete messages thread
**id** (required) - Thread ID

```
client.messages.delete(4)
```

### Retrieve a message
**id** (required) - Message id

```
client.messages.show(4)
```

### Send message to administrator
**subject** (required)
**body** (required)
**recipient**
**thread_id**

```
client.messages.send_to_administrator('test subject', 'test body')
```