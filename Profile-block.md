### Init client instance

```
client = EbanqApi::Client.new
```

### Get user profile data.  
**uid (required)** - The id of the user

```
client.profile.show(1)
```

### Update user profile data
**uid (required)** - The id of the user.   
**params (required)** - Hash of params which needs to update
```
client.profile.update(1, {first_name: 'John', last_name: 'Doe'})
```

### Get list of allowed documents
```
client.profile.list_of_allowed_documents
```