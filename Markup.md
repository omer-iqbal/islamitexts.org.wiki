*** Reference to Quran verses

Links can be made to the Quran verse simply by adding the text `Quran {surah-no}:{verse-no}` as the link.



| Description                | What you type                                     | Renders as                                                           |
| -------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| Reference to a Quran verse | This is mentioned in \[24th verse of Al-Baqarah](quran 2:24) | This is mentioned in [24th verse of Al-Baqarah](https://www.islamitexts.org/quran/2/24)          |
| Reference to a Quran verse | This is mentioned in \<quran 2:24>                | This is mentioned in [Quran 2:24](https://www.islamitexts.org/quran/2/24)                                            |
|                            |                                                   |  or, depending on user's preference:                                            |
|                            |                                                   | This is mentioned in [Al-Baqarah:24](https://www.islamitexts.org/quran/2/24)                                            |
| Reference to a commentary note of the same author | \[text](note:{surah-no}:{verse-no}:{note-no}) | \[See note 66.](note:33:21:66)                    |
| Embed a Quran verse | {quran:{surah-no}:{verse-no}}                            | {quran:2:1}                                                          |
| Embed a Quran verse | [translation]{quran:{surah-no}:{verse-no}}               | [Alif Laam Mim]{quran:2:1}                                           |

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