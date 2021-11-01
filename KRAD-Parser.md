The parseKRAD module is used to parse the [KRAD](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement#radkfilekradfile) dataset.

## parseKRAD

```python
def parseKRad(fileName) -> [string, list]:
    '''Parses all Kanjis and their radicals in the file
    fileName - file location for the KRAD dataset

    yields the Kanji character
    yields a list of radical characters for the Kanji character'''
```

The parseKRAD function is a generator that reads through the KRAD dataset. For input, the functions needs a string representing the KRAD dataset file path. This function reads the text file, parses the information, then yields each entry from the dataset. The function has two outputs:

1. A string representing the Kanji
2. A list of strings representing the radicals in the character