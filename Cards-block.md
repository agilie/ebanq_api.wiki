### Init client instance

```
client = EbanqApi::Client.new
```

### Retrieve a Card
**id** (required) -  The ID of the card to retrieve.

```
client.cards.show(1)
```

### List all cards belonging to user
```
client.cards.list
```
