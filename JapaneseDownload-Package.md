The purpose of this package is to download the datasets from online. These datasets are downloaded into `{current-directory}/data` directory. The datasets that can be downloaded are the JMdict, KANJIDIC, and KRADFILE/RADKFILE datasets (more info in the [Acknowledgement](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement))

# Usage

As stated above, the functions in this package download a files to the `{current-directory}/data` directory. Most functions will create a file with the dataset; however, the KRADFILE and RADKFILE datasets are stored together in a file. With that said, the files for each dataset are as follows:

- JMdict : `{current-directory}/data/JMdict_e_examp.xml`
- KANJIDIC : `{current-directory}/data/kanjidic2.xml`
- KRADFILE : `{current-directory}/data/kradzip/kradfile`
- KRADFILE_extended : `{current-directory}/data/kradzip/kradfile2`
- RADKFILE : `{current-directory}/data/kradzip/radkfile`
- RADKFILE_extended : `{current-directory}/data/kradzip/radkfile2`

## Script Implementation

This package can be imported into your python projects with the following command:

```python
import JapaneseDownload.download as jd
```

Once imported and a `data` folder exists in the current directory, you can use the following to download the specific packages you require:

```python
# Download JMdict
fileName = jd.loadJMdict()

# Download KANJIDIC
fileName = jd.loadKANJIDIC()

# Download KRADFILE/RADKFILE
fileName = jd.loadRadicals()
```

## Stand-Alone

This package can be used outside of a python script using the following terminal command:

```console
user@computer:~$ python -m JapaneseDownload.download [dataset-name]
```

This will create a data file in the current directory and download the specified datasets into the directory. In this example, `dataset-name` is an optional parameter for determining which dataset to download. Below is a list valid names the parameter can use (as of the writing of this wikipage, case insensitive):

- **All/a [default]**: Downloads all datasets
- **JMdict**: Downloads the JMdict dataset
- **KANJIDIC**: Downloads the KANJIDIC dataset
- **RADICALS**: Downloads the KRADFILE/RADKFILE datasets

This method will attempt to create the `data` directory if it does not exist. If the directory does exist, it will display the following message:

```console
user@computer:~$ python -m JapaneseDownload.download [dataset-name]
File 'data' already exists. Existing files may be overwritten. Continue? [[Y]/n]:
```

Enter 'y' if you want to continue, otherwise, enter 'n' and make changes to the directory before continuing.