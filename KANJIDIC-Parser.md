# Dataset
The parseKANJIDIC module is used to parse the [KANJIDIC](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement#kanjidic2) dataset. The dataset is stored with the following structure:

```xml
<character> # List of elements for a Kanji
    <literal> # The Kanji reading
    <codepoint> # List of encodings used to represent the Kanji character
        <cp_value cp_type="xxx"> # Code number for the xxx Standard
    <radical> # List of radical values for the Kanji
        <rad_value rad_type="xxx"> # Radical number for the xxx radical classification method
    <misc> # Miscellaneous information regarding the kanji
        <grade> # Kanji grade level (1-6 Kyouiku Kanji, 8 Jouyou Kanji, 9 Jinmeiyou, 10 Jinmeiyou and Jouyou variant)
        <stroke_count> # Stroke count for the Kanji (if more than 1, first is accepted/true value)
        <variant var_type="x"> # Cross-reference or alternative indexing for Kanji of variant type xxx
        <freq> # Frequency-of-use ranking for modern Japanese (none if not common)
        <jlpt> # Japanese Language Proficiency test level for the post 2010 test (none if not required)
    <dic_number> # Information regarding the index number from different published dictionaries
        <dic_ref dr_type="xxx"> # Index number for the Kanji in reference xxx
        <!dic_ref dr_type="xxx" m_vol='yyy' m_page='zzz'> # If xxx=='moro', then page and volume are included
    <query_code> # Information regarding glyphs
        <q_code qc_type="xxx"> # The query-code value in accordance to the type xxx
        <!q_code qc_type="xxx" skip_misclass='yyy'> # Missclassification attribute of type yyy
    <reading_meaning> # Contains all the readings for the Kanji
        <rmgroup> # List of readings and definitions
            <reading r_type="xxx"> # The reading of the Kanji in different languages (important xxx='ja_on','ja_kun')
            <!reading r_type="xxx" on_type='yyy'> # Currently not used
            <!reading r_type="xxx" r_status='yyy'> # Currently not used
            <meaning> # Meaning associated with the Kanji
            <meaning m_lang='xxx'> # Target language of the meaning (assumed en)
        <nanori> # Japanese reading for names
```

# Usage
## Parsing Function

```python
def parseCharacter(xmlFile) -> [string, list, list, list, list, string, string, list, list, string, string, list, list, list, list, list, list, list, list, list]:
    '''Parse a character from the KANJIDIC dataset
    xmlFile - the file location for the KANJIDIC dataset

    yields the following:
    The Kanji
    List of code numbers
    List of standards for the code numbers
    List of radicals
    List of classifications for the radicals
    Grade level
    Stroke count
    List of cross-reference/alternative indexing
    List of sources for the cross-referencing
    Frequency ranking for common, modern Japanese
    JLPT test level (outdated)
    List of references
    List of indexes for the references
    List of query-code glyphs
    List of query-code types corresponding to the glyphs
    List of mistaken query-codes corresponding to the glyphs
    List of on readings
    List of kun readings
    List of meanings in english
    List of nanori
```

The parseCharacter function is a generator that reads through the KANJIDIC dataset. For input, the function needs a string representing the KANJIDIC dataset file path. This function reads the xml file, parses the information then yields each entry from the dataset. The function then yields the following information:

1. A string with the Kanji character
2. A list of strings representing the code of the character in other datasets
3. A list of strings representing the charactered encoded in other datasets (list index corresponds with previous)
4. A list of strings representing the radicals used to create the character
5. A list of strings representing the classifications of the radicals from the previous list (list index corresponds with previous)
6. A string representing the grade level of the character
7. A string representing the stroke number for the character
8. A list of list that store [the variance of the character, the variant's index]
9. A string representing the frequency-of-use ranking of the character
10. A string representing the level assigned by the Japanese Language Proficiency test
11. A list of strings representing sources that the character is from
12. A list of lists in the form [the source type, volume number, page number] (volume and page may not be provided) (list index corresponds with previous)
13. A list of query codes for the character
14. A list of reference for the query codes (list index corresponds with previous)
15. A list of miss-classified codes often attributed to the character
16. A list of onyomi readings for the character
17. A list of kunyomi readings for the character
18. A list of meanings associated with the character
19. A list of nanori readings for the character

## Example
Below is an example of using this function. This will read every item in the extended KANJIDIC dataset and print the character, Onyomi, and Kunyomi readings for the Kanji.

```python
from JapaneseParsers.parseKANJIDIC import parseCharacter
import os

for kanjiItem in parseCharacter(os.path.join('data', 'kradzip', 'kanjidic2.xml')):
    print(kanjiItem[0])
    print('\tOnyomi:  ' + ', '.join(kanjiItem[15]))
    print('\tKunyomi: ' + ', '.join(kanjiItem[16]))
    print()
```