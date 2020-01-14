### Init client instance

```
client = EbanqApi::Client.new
```

Some examples:

### Load specific system settings (currencies)

```
client.settings.currencies
```

### Load specific system settings (countries)
```
client.settings.countries
```

### Update user security question and password
**security_question_id** (required)  
**security_question_answer** (required)  
**options** - hash of options for request  
```
client.settings.update(9, 'cat', {old_password: "in do labore tempor", new_password: "velit ut nisi", pending_executed: -53369806, user_transfer: -43209232})
```
