## push_guess()

#### Summary
Pushes a `guess` dictionary built using the [guessit](https://pypi.python.org/pypi/guessit) library to the NZBGet Server. Guess variables are used to identify elements of the content downloaded. It's important to note that only the variables that were detected are set.  Common [guessit](https://pypi.python.org/pypi/guessit) library) variables used are:

| Variable | Description |
| -------- | ----------- |
| audioChannels | The number of audio channels
| audioCodec | The audio codec used
| episodeNumber | The episode number of the video (usually used with TV Shows)
| language | The language
| releaseGroup | The group taking credit for the content
| season | The season associated with the content (if it includes multiple releases of a span of time)
| title | The title of the content (this is almost always populated with content)
| type | Identifies the content (as a category), such as **movie**, **tv**, etc...
| videoCodec | The video codec used
| website | The website that was extracted from the content that it is paired to

#### Definition
```PYTHON
push_guess(guess)
```

#### Parameters
| Variable | Expected | Required | Description
| -------- | -------- | -------- | -----------
| guess | dict() | **Yes** | The results from a call to the [guessit](https://pypi.python.org/pypi/guessit) library.

#### Returns
* **True** if the values were pushed correctly.
* **False** if the value could not be pushed due to an error.