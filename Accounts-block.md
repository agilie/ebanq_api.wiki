### Init client instance

```
client = EbanqApi::Client.new
```

Some examples:

### Retrieve an account  
**id (required)** - The ID of the account to retrieve.   
**options** - hash of options for request, e.g. {perpage: 2, page: 1, sort: 'date'}

```
client.accounts.show(1, {perpage: 2, page: 2})
```

### List of all accounts belonging to user.
**uid** - The ID of the account to retrieve.
```
client.accounts.list
```

