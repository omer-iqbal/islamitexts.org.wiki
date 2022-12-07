Welcome to the islamitexts.org wiki!

## URL Schemes

| View                       | URL template                                                          | Example                                      |
| -------------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| Search query               | /search?q=                                                            | /search?q=                                   |
| Single page verse view     | /quran/surahs/{surah-no}/verses/{verse-no}                            | /quran/surahs/1/verses/7                     |
| Commentary view of a verse | /quran/commentaries/{author-name}/surahs/{surah-no}/verses/{verse-no} | /quran/commentaries/asad/surahs/1/verses/7   |
| Author page                | /author/{author-name}                                                 |                                              |

### Links

| Function                   | Format                                            | Example                                                              |
| -------------------------- | ------------------------------------------------- | -------------------------------------------------------------------- |
| Reference to a Quran verse | \[text](quran:{surah-no}:{verse-no})              | \[This verse says ALM](quran:2:1)                                    |
| Reference to a Quran verse | \<quran:{surah-no}:{verse-no}>                    | \<quran:2:1>                                                         |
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