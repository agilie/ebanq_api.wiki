Init client instance

```
client = EbanqApi::Client.new
```

Get user profile data.  
**uid (required)** - The id of the user

```
client.profile.show(uid)
```