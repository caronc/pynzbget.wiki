## push_mark()

#### Summary
Allows you to mark retrieved content which is presumed to be good unless otherwise told so (but this call).

#### Definition
```PYTHON
# from nzbget import Mark
push_mark(mark=Mark.BAD)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| mark | string | No | Defaults to **Mark.BAD**<br />The marking you want to assign to the file

#### Returns
* **True** if the value was pushed correctly to the server.
* **False** if the value could not be pushed due to an error.

#### Notes
You can import these priority levels from a class which is a more proper approach of handling the levels when assigning them.  This way in the event they change in the future, the class can accommodate these for you automatically.
```PYTHON
from nzbget import Mark

print Mark.BAD  # prints "BAD"
print Mark.GOOD  # prints "GOOD"
```