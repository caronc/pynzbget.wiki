## push_directory()

##### Summary
Pushes an update to the **NZBPP_DIRECTORY** or **NZBPP_FINAL_DIR** environment variable to the server letting it know that it's changed.  You only want to do this if infact it has changed... If your script manipulates the content, movies it, etc; you will want to use this method to alert other scripts of the new location they should work out of.

##### Definition
```PYTHON
push_dnzb(directory=None, final=False)
```

##### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| directory | string | No | The new directory you want alert the NZBGet server about. 
| final | boolean | No | Defaults to **False**<br />* When set to **True** the the **NZBPP_FINAL_DIR** is pushed to the NZBGet server. If left at **False** the the **NZBPP_DIRECTORY** is pushed to the NZBGet server.

##### Returns
* **True** if the values wer not pushed correctly.
* **False** if the value could not be pushed due to an error.