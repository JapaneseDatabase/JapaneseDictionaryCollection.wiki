The parseRADK module is used to parse the [RADK](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement#radkfilekradfile) dataset.

## parseRADK

```python
def parseRadK(fileName) -> [string, string, list]:
    '''Parses all radicals and Kanji using the radicals in the file
    fileName - file location for the KRAD dataset

    yields the radical character
    yields the stroke count for the radical
    yields a string Kanji character using the radical'''
```

The parseRADK function is a generator that reads through the RADK dataset. For input, the function needs a string representing the RADK dataset file path. This function reads the text file, parses the information, then yields teach entry from the dataset. The function has three outputs:

1. A string representing the radical
2. A string representing the number of strokes the radical uses
3. A list of strings representing Kanji that use the radical