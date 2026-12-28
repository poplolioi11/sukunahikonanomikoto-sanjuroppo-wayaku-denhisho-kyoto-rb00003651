# 《少名彦名命三十六法和薬伝秘書》轉錄（京都大学附属図書館 富士川文庫藏寫本）

## Sukunahikonanomikoto sanjūroppō wayaku denhisho, a transcription of the Fujikawa Collection manuscript at Kyoto University Library

曲宸宇 · Chen-Yu Chu  |  v0.2.0  |  AI 校讀本 · AI-reviewed transcription

京都大學富士川文庫《少名彦名命三十六法和薬伝秘書》以漢字記音，間有片假名細註。封面、題簽和卷首的題名各有出入，卷末另見天明三年與文化六年的記載。轉錄以欄號區分正文、旁註和傳抄題記，便於比較江戶時代醫書的記音方式與傳本線索。全冊 19 幅共 347 欄，經兩次獨立 AI 辨讀與逐幅回圖校讀，保留 226 筆疑讀和 12 筆缺口，未經人工通校。

This manuscript in the Fujikawa Collection at Kyoto University Library uses Chinese characters for their sounds and includes small katakana annotations. Its title varies across the labels and opening text. Closing inscriptions refer to Tenmei 3 and Bunka 6. Stable column identifiers support comparisons of phonetic writing, annotations and copying history in Edo-period medical manuscripts. Two independent AI readings and image-based adjudication cover 19 images and 347 columns. The transcription retains 226 uncertainty annotations and 12 gaps. Full human collation remains outstanding.

## 檔案導讀 · Files

- `text.txt`　原字版，按幅、按欄排列。  Diplomatic text by image and column.
- `text-reading.txt`　正文閱讀版。  Reading text with recorded display marks.
- `document.json`　原字、疑讀、缺口、影幅連結及定位資訊。  Text, uncertainties, gaps and canvas references.
- `text.tei.xml`　TEI P5，欄號與 JSON 對應。  TEI with matching column IDs.
- `source-annotations.tsv`　原件標記，含不在閱讀版顯示的點畫。  Includes non-displaying marks.
- `NOTES.md` · `METHODS.md` · `RIGHTS.md`　底本說明、方法及權利。  Source notes, methods and rights.
- `CITATION.cff` · `SHA256SUMS`　引用與完整性校驗。  Citation and checksums.

## 查一處疑字 · Inspect an uncertain reading

在 document.json 搜尋 p004-c001，查看「吹」的疑讀記錄。其位置以原字串自零起算，offset 1 指圈號後的一字。依該頁的 id 可回查第 4 幅。

Find p004-c001 in document.json. The uncertainty at offset 1 concerns 吹 immediately after the circle. Follow the page identifier to canvas 4 to compare the reading with the image.

[京都大学附属図書館所蔵『少名彦名命三十六法和薬伝秘書』](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003651)

<!-- ancient-archive-citation:start -->

## 版本與引用 / Version and citation

引用本次轉錄請使用 [v0.2.0 版本 DOI](https://doi.org/10.5281/zenodo.25724613)。查閱同一作品的歷次版本，請使用[全版本 DOI](https://doi.org/10.5281/zenodo.25724612)。

Cite [v0.2.0](https://doi.org/10.5281/zenodo.25724613) for this transcription. The [series DOI](https://doi.org/10.5281/zenodo.25724612) links all versions.

封包內的校驗清單適用於 [GitHub 固定發行包](https://github.com/poplolioi11/sukunahikonanomikoto-sanjuroppo-wayaku-denhisho-kyoto-rb00003651/releases/tag/v0.2.0)和 Zenodo 的同一份 ZIP。主分支的說明與引用資料會隨封存資訊更新。

The checksums in the release apply to the identical ZIP on GitHub and Zenodo. Documentation and citation metadata on the main branch may be updated after archiving.

<!-- ancient-archive-citation:end -->
