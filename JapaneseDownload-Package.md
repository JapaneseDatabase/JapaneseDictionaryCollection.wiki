The purpose of this package is to download the datasets from online. These datasets are downloaded into `{current-directory}/data` directory. The datasets that can be downloaded are the JMdict, KANJIDIC, and KRADFILE/RADKFILE datasets (more info in the [acknowledgement](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement))

# Usage

## Stand-Alone Usage

This package can be used outside of a python script using the following terminal command:

```console
user@computer:~$ python -m JapaneseDownload.download [dataset-name]
```

This will create a data file in the current directory and download the specified datasets into the directory. In this example, `dataset-name` is an optional parameter for determining which dataset to download. Below is a list valid names the parameter can use (as of the writing of this wikipage, case insensitive):

- **All/a [default]**: Downloads all datasets
- **JMdict**: Downloads the JMdict dataset
- **KANJIDIC**: Downloads the KANJIDIC dataset
- **RADICALS**: Downloads the KRADFILE/RADKFILE datasets