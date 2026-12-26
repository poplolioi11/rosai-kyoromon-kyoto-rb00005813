# 《労際虚労門》轉錄（京都大学附属図書館 富士川文庫，嘉永元年寫本）

## Rōsai kyorōmon, an 1848 manuscript in the Fujikawa Collection at Kyoto University Library

曲宸宇 · Chen-Yu Chu  |  v0.2.0  |  AI 校讀本 · AI-reviewed transcription

井並顕菴《労際虚労門》以漢字和片假名記述虛勞，夾有雙行細註與行旁小字。京都大學富士川文庫藏本外題《労際虚労門秘書》，卷末識語記嘉永元年十月下旬寫畢。轉錄保留封面題記、原字與欄位位置，可供研究江戶晚期醫書的傳抄、用字和旁訓。全冊 41 幅，共 599 欄。兩次獨立 AI 辨讀及逐幅回圖後，仍有 1247 筆疑讀標記和 46 筆缺口標記，尚未經人工通校。

Rōsai kyorōmon, attributed in the catalogue to 井並顕菴, discusses debility in a mix of kanji and katakana. The copy in Kyoto University’s Fujikawa Collection bears the longer cover title 労際虚労門秘書. Its colophon dates the completion of copying to the last third of the tenth month of Kaei 1 (1848). The transcription links 599 columns to 41 images for the study of medical writing, manuscript transmission and interlinear glosses in late Edo Japan. Two independent AI readings and image review leave 1247 uncertainty annotations and 46 gap annotations. Full human collation is outstanding.

## 檔案導讀 · Files

- `text.txt`　原字版，按幅、按欄排列。  Diplomatic text by image and column.
- `text-reading.txt`　正文閱讀版。  Reading text with recorded display marks.
- `document.json`　原字、疑讀、缺口、影幅連結及定位資訊。  Text, uncertainties, gaps and canvas references.
- `text.tei.xml`　TEI P5，欄號與 JSON 對應。  TEI with matching column IDs.
- `source-annotations.tsv`　原件標記，含不在閱讀版顯示的點畫。  Includes non-displaying marks.
- `NOTES.md` · `METHODS.md` · `RIGHTS.md`　底本說明、方法及權利。  Source notes, methods and rights.
- `CITATION.cff` · `SHA256SUMS`　引用與完整性校驗。  Citation and checksums.

## 查一處疑字 · Inspect an uncertain reading

在 document.json 搜尋 p017-c011，查看 uncertainties 中的「五」和空字串候選，再依該頁的 id 回查館方第 17 幅。原始字位以 text 為準，不能用加上句讀後的字串計算。

Find p017-c011 in document.json and inspect the alternative readings for 五. Follow the page id to the source canvas. Offsets refer to the unpunctuated field text before any separately stored marks are inserted.

[京都大学附属図書館所蔵『労際虚労門』](https://rmda.kulib.kyoto-u.ac.jp/item/rb00005813)

<!-- ancient-archive-citation:start -->

## 版本與引用 / Version and citation

引用本次轉錄請使用 [v0.2.0 版本 DOI](https://doi.org/10.5281/zenodo.25650674)。查閱同一作品的歷次版本，請使用[全版本 DOI](https://doi.org/10.5281/zenodo.25650673)。

Cite [v0.2.0](https://doi.org/10.5281/zenodo.25650674) for this transcription. The [series DOI](https://doi.org/10.5281/zenodo.25650673) links all versions.

封包內的校驗清單適用於 [GitHub 固定發行包](https://github.com/poplolioi11/rosai-kyoromon-kyoto-rb00005813/releases/tag/v0.2.0)和 Zenodo 的同一份 ZIP。主分支的說明與引用資料會隨封存資訊更新。

The checksums in the release apply to the identical ZIP on GitHub and Zenodo. Documentation and citation metadata on the main branch may be updated after archiving.

<!-- ancient-archive-citation:end -->
