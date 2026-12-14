# Blaðaklippa í Story

Notaðu þetta snið þegar notandi vill birta tilvitnun inni í blaðagrein í 9:16. Viðmiðið er [samþykkt Morgunblaðsuppsetning](sources.md#blaðaklippa-í-story--14-desember-2026). [HTML-sniðmátið](../assets/templates/bladaklippa.html) geymir lög, litagildi, stafabil og hnit. Aðlagaðu letur, dálka og höfundarmerkingu að blaðinu ef miðillinn er annar.

## Efnið

1. Staðfestu blaðsheiti, útgáfudag, fyrirsögn, höfund og orðréttan texta í gögnum notanda eða greininni. Notaðu skjáskot sem fyrirmynd að umbroti. Settu greinina aftur upp með raunverulegu letri. Ekki stækka skjáskotið.
2. Byrjaðu beint á tilvitnuninni. Hafðu stutta setningu á eftir úr sömu grein ef hún er til og rúmast. Settu hana í sömu stærð, án áherslulitar. Fjarlægðu aðeins bandstrik sem urðu til við línuskipti. Ekki bæta við gæsalöppum eða breyta orðalagi.
3. Fylgdu [gæðareglu um þingmannamyndir](../SKILL.md#framleiðsluregla--samsett-grafík-ekki-myndlíkan). Veldu helst frumskrá ljósmyndarinnar úr greininni. Lítil höfundarmynd úr skjáskoti hentar ekki. Eftir skurð þurfa að vera minnst 364 × 432 raunverulegir myndpunktar í þessum ramma. Þéttari skurður krefst stærri frumskrár. Athugaðu skerpu og þjöppun sérstaklega. Ef góð mynd fæst ekki skaltu sleppa ljósmyndarammanum, halda nafni höfundar og laga textaflæðið eða biðja um frumskrá ef portrett er áskilið.

## Uppsetning við 1080 × 1920

- Settu greinartexta í skáa, óskýra dagblaðsdálka undir klippunni. Dekkja má bakgrunninn við blaðsheiti og dagsetningu. Efst til vinstri er blaðsheitið í hvítu Roboto Black, 42 px, hástöfum. Hægra megin er dagsetning í Blacker Pro Display Condensed Regular, 48 px, í Sól `#dbb765`.
- Hvíta blaðið `#ffffff` nær yfir alla breiddina frá y = 320 að y = 1600. Hafðu beina kanta, vægan skugga og um 62 px textaspássíur. Engin rif, gulnun, blá umgjörð eða sjálfvirk flokksmerki.
- Fyrirsögn Morgunblaðsins er í MblCentury Bold, 92 px. Hægra megin undir henni er „Pistill“ í Franklin Gothic Heavy, 59 px, ef sú merking á við. Þar undir kemur portrett og nafn í MblCentury Roman, 54 px. Notaðu merkingu heimildarinnar.
- Meginmál er í MblCentury Roman, 73 px með 93 px línuhæð, í litnum `#211f1e`. Fyrstu sjö línurnar rúmast vinstra megin við höfundardálkinn. Síðan nær textinn yfir 956 px breidd. Stilltu línuskil eftir lengd og merkingu. Aðlagaðu dálkinn ef nafn eða fyrirsögn tekur meira pláss.
- Dragðu Sól, sama lit og í dagsetningunni, á bak við valin orð í hverri línu. Hafðu endana örlítið óreglulega. Ef notandi vill sleppa áherslu á innskoti skaltu loka merkingunni á undan því og opna hana aftur á eftir. Orðin standa áfram í textanum.

## Vinnsla og prófun

1. Afritaðu HTML-sniðmátið í vinnumöppuna. Lagfærðu slóðir í `../fonts/` að Roboto og Blacker úr pakkanum eða felldu leturskrárnar inn í staðbundið vinnuafrit. Sniðmátið sækir MblCentury Roman og Bold frá útgefanda. Ef það tekst ekki skaltu vísa á staðfestar staðbundnar leturskrár. Franklin Gothic Heavy þarf að vera aðgengilegt á tölvunni. Staðfestu hvaða letur vafrinn notar.
2. Fylltu út `header`, `h1`, `aside` og `.excerpt`. Notaðu `<br>` fyrir línuskil og `<mark>` utan um hvert áherslusvæði. Settu framhaldið í `.next`. Kóðaðu sértákn greinartextans fyrir HTML. Settu málsgreinar í `#columns` og stutt orðasamband úr greininni í `#subhead` fyrir óskýra bakgrunninn. Notaðu eingöngu efni úr viðkomandi grein.
3. Stilltu `src` og `alt` á myndinni. Sjálfgefið er miðjuskurður. Til að stilla hann handvirkt má setja t.d. `data-width="873" data-left="-365" data-top="-5"` á `img`. Þetta eru breidd allrar myndarinnar og hliðrun í punktum miðað við efra vinstra horn rammans. Veldu gildin fyrir hverja mynd. Sniðmátið hafnar stækkun og skurði sem skilur eftir eyðu.
4. Opnaðu vinnuafritið í Chromium við 1080 × 1920 og tvöfaldan pixlaþéttleika. Bíddu eftir `await page.evaluate(() => window.completeStory)` í Playwright. Leiðréttu letur, mynd eða línuskil ef prófunin bregst. Vistaðu skjámynd af síðunni í 2160 × 3840 og minnkaðu í 1080 × 1920 PNG með Lanczos. Geymdu breytanlegt afrit með virkum slóðum eða innfelldum eignum.
5. Berðu texta og auðkennd orð saman við heimild og beiðni. Skoðaðu PNG í 100% stærð og við 270–360 px breidd. Athugaðu sérstaklega andlit, íslenska stafi, síðustu línuna, skil við mynd og hvort öll áherslan sé innan spássíu. Ef textinn er of langur skaltu stytta fyrst textann utan tilvitnunar. Haltu tilvitnuninni heilli.
