# 《眼科發蘊》（和田泰然譯稿，千葉大學附屬圖書館亥鼻分館，國書 300055006） / Ganka hatsuun — Wada Taizen’s Japanese Translation of Georg Friedrich Most on Ophthalmology

《眼科發蘊》是日本醫家和田泰然的眼科譯稿。千葉大學亥鼻分館藏本卷首署「江戸　和田泰然　譯稿」，國書資料庫著錄原著者為 Georg Friedrich Most。書中描述眼部發紅、疼痛、畏光等現象，以「顯證」「預後」「區別」等小標題組織說明。漢字、片假名與音譯詞並列，便於追查歐洲眼科概念在近世日本的譯名及其在不同段落中的用法。

部分轉錄。第 021 幅涉及感染操作，僅保留版面與欄號，20 欄各以〓代示，不計為已校正文。一冊 34 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganka hatsuun is Wada Taizen’s Japanese translation of ophthalmological writing attributed to Georg Friedrich Most in the Union Catalogue Database of Japanese Texts. The copy at Chiba University Library describes redness, pain and sensitivity to light under headings for symptoms, prognosis and distinctions between disorders. Its combination of kanji, katakana and phonetic transcriptions allows readers to trace how European ophthalmic terms entered Japanese medical writing.

Partial transcription. Frame 021 is excluded from textual review because it contains a procedure involving infection. Its 20 columns are represented by 〓 for layout only. All 34 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055006-ganka-hatsuun/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055006) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055006/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055006-ganka-hatsuun)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

第 003 至 032 幅共 583 欄。第 003 幅左面起書題與題署。先讀右面 R，再讀左面 L，各面由右至左，每欄由上往下。「003L03」即第 003 幅左面右起第三個有字欄。第 023 幅右側書眉有三行短註，見[逐幅記錄](frames.tsv)。第 033 幅有藏印和館號，無正文。

021 每欄〓代表整欄省略。每欄另起一行。〔 〕可標小標題、夾注或小字，〔右｜左〕為雙行小注。保留片假名、合字與圈記。〖 〗為暫讀，□ 為未辨。囗、〼表示原書留空的方框。 分幅文字及 PDF 按幅排列，PDF 頁邊列欄號，頁首連至原圖。無幅號文字每欄一行。各閱讀格式均不補現代標點。版面記錄共 959 個區塊，其中 583 個有主欄編號。相鄰欄框可能因手寫筆勢而重疊。

第 021 図の本文は省略しました。各行の〓は省略記号です。本文は第 003 図から第 032 図までの計 583 行です。各見開きの右側から左側へ、各行は上から下へ読みます。片仮名、合字、丸印を残し、現代の句読点は補っていません。〔 〕は小見出しや注記、小字を示し、二行の割注は〔右｜左〕の順に記しました。〖 〗は仮の読み、□は判読できない字、囗と〼は原本の空欄を示します。第 023 図右側の上欄にある短い三行は、図の注記に記載しています。

Frames 003–032 contain 583 handwritten columns. Read the right side first and each side from right to left. Frame 003 begins on the left. The notes for frame 023 record three short lines in the upper margin on the right. The 959 layout regions include the 583 numbered columns. Their bounding boxes may overlap.

Each reading format preserves Japanese kana, ligatures and circles without adding modern punctuation. Each column starts on a new line. The PDF gives column identifiers and links to source images. The continuous text omits frame headings. Brackets 〔 〕 mark short headings, annotations or small writing. Paired lines appear in 〔right｜left〕 order. Tentative readings use 〖 〗 and unread characters use □. The signs 囗 and 〼 represent empty boxes in the manuscript.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 217 段欄內成對的〔 〕，包括小標題、夾注及小字。單獨的原書括號照錄，不跨欄補配。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Unpaired manuscript brackets remain literal. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 52 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 52 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055006-ganka-hatsuun/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄記錄漢字、片假名、合字、圈記與小注。透字不重錄。用欄號及原幅連結核對題署、譯名、破損與疑讀。未按現代醫學術語改寫原詞。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Columns preserve kanji, katakana, ligatures, circles and smaller notes. Show-through is excluded. Column identifiers and image links locate the attribution, translated terms, damaged passages and tentative readings. Historical terms have not been modernized.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-10620，74664。館目作「眼科発薀」，原題字形見第 002、003 幅。第 003 至 032 幅有正文。未據譯者生平或文內紀年推定此本抄寫日期。館方影像未附。僅供歷史研究。部分轉錄。第 021 幅涉及感染操作，僅保留版面與欄號，20 欄各以〓代示，不計為已校正文。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10620, 74664. Source DOI 10.20730/300055006. The catalogue title is 眼科発薀. See frames 002 and 003 for the title forms. Frames 003–032 carry text. The date of this copy has not been established. No library images are included. For historical research only. Partial transcription. Frame 021 is excluded from textual review because it contains a procedure involving infection. Its 20 columns are represented by 〓 for layout only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼科發蘊》（和田泰然譯稿，千葉大學附屬圖書館亥鼻分館，國書 300055006） / Ganka hatsuun — Wada Taizen’s Japanese Translation of Georg Friedrich Most on Ophthalmology*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055006-ganka-hatsuun/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055006-ganka-hatsuun/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
