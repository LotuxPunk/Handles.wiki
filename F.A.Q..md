## JavaException => String cannot be cast as Double (Or something like that)
You probably do a `io.read()` to get an information. So, in LUA when you do a `read` you gonna get a string value. You have to convert your variable to a number.

```
local stringValue = io.read()
local numberValue = tonumber()
```