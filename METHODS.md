# 辨讀與校核 · Methods

依京都大學 IIIF 影幅次序固定 19 幅影像及各自的 SHA-256。Claude Opus 5.5 在獨立工作階段完成兩次圖讀，第二讀未提供第一稿。未另用 OCR 文字稿。

Each of the 19 images was bound to its SHA-256 digest in Kyoto IIIF order. Claude Opus 5.5 read the images in two independent passes. The second pass had no access to the first reading. Neither pass used a separate OCR text.

兩稿固定後，AI 按原圖逐幅核對 187 項差異與 16 項高風險一致讀法。第 10、15、18 幅依既有校讀理由把兩稿的合欄分段對齊，保留原讀和疑缺。第 18 幅正文及細註重見的「己巳」合錄一次。全書另記 31 筆原件標記。疑讀和缺口可能重疊，不能相加當成錯字數。

After both readings were frozen, AI review checked 187 differences and 16 higher-risk agreements against the images. On images 10, 15 and 18, source spans were partitioned to match the reviewed columns while preserving the original readings and annotation offsets. The duplicated 己巳 on image 18 appears once in the reviewed text. The marks table records 31 marks. Uncertainties and gaps may overlap.

欄內位置以 Unicode 碼點自零起算。原字版、閱讀版、TEI、JSON 和標記表依欄號相互核對。AI 校讀完成，未經人工雙校、專家審定或同儕審查，未以人工標準本量測字元錯誤率。

Offsets count Unicode code points from zero. Both text files, TEI, JSON and the marks table were checked by column ID. Review was by AI. Human double collation, expert assessment and peer review remain outstanding. No character error rate was measured against a human reference.
