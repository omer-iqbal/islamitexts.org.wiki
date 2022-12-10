*** Reference to Quran verses

Links can be made to the Quran surah using the text `Quran {surah-no}` and to a verse using `Quran {surah-no}:{verse-no}` as the link.

| Description                | What you type                                     | Renders as                                                           |
| -------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| Reference to a Quran surah | This is mentioned in \[the following surah](quran 2). | This is mentioned in [the following surah](https://www.islamitexts.org/quran/2/1).           |
| Reference to a Quran verse | This is mentioned in the \[24th verse of Al-Baqarah](quran 2:24). | This is mentioned in the [24th verse of Al-Baqarah](https://www.islamitexts.org/quran/2/24).          |
| Reference to a Quran surah | This is mentioned in \<quran 2>.                | This is mentioned in [Al-Baqarah](https://www.islamitexts.org/quran/2/1).<br/> or, depending on user's preference:<br/> This is mentioned in [surah called Cow](https://www.islamitexts.org/quran/2/1).                     |
| Reference to a Quran verse | This is mentioned in \<quran 2:24>.                | This is mentioned in [the Quran 2:24](https://www.islamitexts.org/quran/2/24).<br/> or, depending on user's preference:<br/> This is mentioned in [Al-Baqarah:24](https://www.islamitexts.org/quran/2/24).                     |

A Quran verse can be directly embedded in the text by enclosing the reference in `{{` and `}}`. A translation is presented in the language in which the article is written. Typing `{{quran 1:1}}` will yield the following output:

بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ<br/>
In the name of Allah, Most Gracious, Most Merciful. (The Quran 1:1)

The translation selection varies based on the user's preferences. The translation is not shown if the language is Arabic. In that case, it will be rendered like the following:

بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ (الفاتحة 1)

Reference to a Quran commentary note of the same author can be made by using `quran note {surah-no}:{verse-no}.{note-no}` syntax. For example:

See note \[24 of v. 7](quran note 1:7.24).

### Indexing

| Function                   | Format                                            | Example                                                              |
| -------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| Index a verse              | {text}(quran:{surah-no}:{verse-no})               | {this verse explains...}(quran:2:2)                                  |
| Index a verse range        | {text}{quran:{surah-no}:{verse-start}-{verse-end} | {verses 2 to 32 explain}(quran:2:2-32)                               |
| Index a term               | {{text\|term}}                                    | {{Ka'bah\|kabah}}                                                    |


| Function                   | Format                                            | Example                                                              |
| -------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| Index a verse              | \<verse-explanation surah="{surah-no}" verse="{verse-no}">text\</verse-explanation>               | {this verse explains...}(quran:2:2)                                  |
| Index a verse range        | \<verses-explanation surah="{surah-no}" verse-start="{verse-no}" verse-end="{verse-no}">text\</verses-explanation >               | {These verses explain...}(quran:2:2-5)                                  |                           |
| Index a term               | {{text\|term}}                                    | {{Ka'bah\|kabah}}                                                    |


Entities
* Quran
  * Surah
    * Name
    * Name translation
    * Place of revelation
    * No. of verses
    * Analyses
  * Arabic verse
  * Verse translation
    * Verse commentary note
  * Group of verses
    * Text before verses
    * Text after verses
* Narrative
  * Chain of transmission
    * Person
  * Text of narrative
* Book
  * Chapter
    * Page no
* Concepts