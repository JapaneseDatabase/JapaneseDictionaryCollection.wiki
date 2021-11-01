The parseJMdict module is used to parse the [JMdict](https://github.com/JapaneseDatabase/JapaneseDictionaryCollection/wiki/Acknowledgement#jmdict) dataset. The dataset is stored in an xml file with the following structure:

```xml
<entry> # Contains the list of elements
    <ent_seq> # The sequence number of the entry
    <k_ele> # The non-kana elements of the word
        <keb> # The word or short phrase
        <ke_inf> # Information regarding the word
            -ateji "ateji (phonetic) reading"
            -ik "word containing irregular kana usage"
            -iK "word containing irregular kanji usage"
            -io "irregular okurigana usage"
            -oK "word containing out-dated kanji or kanji usage"
            -rK "rarely-used kanji form"
        <ke_pri> # Record information regarding the entry
            -news1 "word frequency in first 12,000 of "wordfreq" by Alexandre Girardi"
            -news2 "word frequency in second 12,000 of "wordfreq" by Alexandre Girardi"
            -ichi1 "appear frequenty in "Ichimango goi bunruishuu", Senmon Kyouiku Publishing, Tokyo, 1998
            -ichi1 "appear infrequenty in "Ichimango goi bunruishuu", Senmon Kyouiku Publishing, Tokyo, 1998
            -spec1/spec2 "common words not included in other lists"
            -gai1/2 "common loanwords, based on the wordfreq file"
            -nfxx "frequency of word in wordfreq file in the xxth set of 500
    <r_ele> # The reading element of the word
        <reb> # The word or short phrase
        <re_nokanji> # Null marker indicating reb is not true reading of kanji [foreign place names, gairaigo, etc]
        <re_restr> # Indicates that <r_ele> only applies to specific <k_ele>
        <re_inf> # Information regarding the word
            -gikun "(meaning as reading) or jukujikun (special kanji reading)"
            -ik "word containing irregular kana usage"
            -ok "out-dated or obsolete kana usage"
            -uK "word usually written using kanji alone"
        <re_pri> # Record information regarding the entry (same as ke_pri)
    <sense> # Translation information of the word
        <stagk> # Indicates that sense is restricted to specified non-kana element
        <stagr> # Indicates that sense is restricted to specified read element
        <xref> # Cross-reference to another entry with similar sense
            -keb
            -reb
            -keb・reb
            -keb・sense number
            -keb・reb・sense number
        <ant> # Cross-reference to another entry that is antonym (same list as <xref>)
        <pos> # Indicates part-of-speech
        <field> # Information regarding field of appliation
        <misc> # Other relevant information about entry
        <lsource> # Information regarding source of the word (if no text, same as gloss)
        <!lsource xlm:lang="xxx"> # lsource with language in ISO 639-2 standard
        <!lsource ls_type="#IMPLIED"> # lsource with indication of how much loanword
            -full [implied] "fully describes the source of the loanword"
            -part "partially describes the source of the loanword"
        <!lsource ls_wasei="#IMPLIED"> # lsource with indication of how Japanese word is constructed from source (example wasei-eigo)
            -n [implied] "is not wasei"
            -y "is wasei"
        <dial> # Indicates regional dialects associated with entry
        <gloss> # Equivalent word or phrase to the entry
        <example> # Stores examples associated with the sense
            <ex_srce exsrc_type="xxx"> # The source number of the sentences from xxx
            <ex_text> # the word (including conjugation) in the example
            <ex_sent xml:lang='xxx'> # The example sentence in the xxx language
        <!gloss xml:lang='xxx'> # Gloss with language in ISO 639-2 standard
        <!gloss g_gend="#IMPLIED"> # Indicates gender of the gloss in the target language
        <pri> # Highlights particular word in target language strongly associated with entry
        <s_inf> # Sense-information about the entry
```

This is a lot of information to understand. Hopeful you will find that the parseJMdict module is easier to understand. Since most of the functions are used to interpret this data, we will be discussing the parseEntries function since it combines everything together.

## parseJMdict

```python
def parseEntries(xlmFile) -> [bool, dict]:
'''Parses all the entries in a JMdict
xlmFile - the file path for the JMdict file

yields boolean determine if word is only Kana (True) or not (False)
yields dictionary for either Kana of non-Kana words
'''
```

The parseEntries function is a generator that reads through the JMdict dataset. For input, the function needs a string representation of the JMdict dataset file path. This functions reads the xml file, parses the information, then yields each entry from the dataset. The function has two outputs, one is a boolean, the other is a dictionary with the parsed word. The boolean is used to determine which type of word the dictionary has parsed and the form that the resulting dictionary will take.

### Word Contains Kana Elements (True)

When the boolean is True, this indicates that the word contains only Kana elements. This also means that the word is written as it is pronounced. The dictionary representation for this word is:

```python
{word:
  'synonyms': synonyms,
  'antonyms': antonyms,
  'part_of_speech': part_of_speech,
  'fields': fields,
  'info_def': definition_information,
  'source': source,
  'dialects': dialets,
  'phrases': phrases,
  'association': association,
  'sensory': sensory,
  'examples': examples,
  'info_word': word_information,
  'record': record
}
```

### Word Contains Non-Kana Elements (False)

When the boolean is True, this indicates that the word contains non-Kana elements. This also means that the word is not written as it is pronounced and the pronunciation needs to be specified. These words can have different meanings depending on how they are pronounced. The dictionary representation for these words are:

```python
{word:
  pronounce:{
    'synonyms': synonyms,
    'antonyms': antonyms,
    'part_of_speech': part_of_speech,
    'fields': fields,
    'info_def': definition_information,
    'source': source,
    'dialects': dialets,
    'phrases': phrases,
    'association': association,
    'sensory': sensory,
    'examples': examples,
    'info_word': word_information,
    'record': record
  }
}
```

### Variables

- word:  a string representing the word/expression entry
- pronounce: a string representing how the word is pronounced
- synonyms: a list of strings of Japanese words that are similar in meaning
- antonyms: a list of strings of Japanese words that are opposite in meaning
- part_of_speech: a list of strings of part of speech descriptions
- fields: a list of strings of tags representing fields where the word is often used
- definition_information: a list of strings of miscellaneous information regarding the word/definition
- source: a dictionary in the following form `{lsource:{'lang':language, 'lstype':lstype, 'wasei':wasei}}`
  - lsource: a string representing the source of a word adopted from another language
  - language: a string representing the language of the lsource
  - lstype: a string representing whether the lsource fully or partially describes the Japanese word
  - wasei: a string representing whether the Japanese word was constructed from the lsource 
- dialets: a list of strings representing difference in dialect
- phrases: a dictionary in the following form `{gloss:{'lang':language, 'gender':gender}}`
  - gloss: a string representing the word or phrase equivalent to the Japanese word
  - language: a string representing the language the gloss originate from
  - gender: a string representing the gender specificity of the gloss
- associations: a list of strings representing a word strongly associated with the Japanese word
- sensory: a list of strings representing sensory information regarding the Japanese word
- example: a list of tuples representing examples sentences in the form `(source, form, english, japanese)`
  - source: a string representing source where the word is found
  - form: a string representing the Japanese word conjugated in the sentence
  - english: a string representing the English translation of the sentence
  - japanese: a string represnting a sentence in Japanese using the word