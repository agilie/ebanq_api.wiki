```
client = EbanqApi::Client.new
client.profile.show(1)

# success response
{}

# error response
# {"code"=>403, "message"=>"Access denied for user John"} (EbanqApi::Forbidden)
```