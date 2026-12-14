---
name: midflokkurinn-asynd
description: Create and edit Miðflokkurinn-branded videos and visual materials. For newspaper clipping Stories (blaðaklippa), recreate the article layout with a highlighted excerpt and a sharp original portrait. For video and speech clips, select and sequence excerpts, tighten pauses, reframe, subtitle Icelandic speech, and add requested source-document inserts while preserving meaning. Use real typography and supplied brand assets. Use when this skill or Miðflokkurinn branding is requested; a mere mention of the party does not trigger it. Also holds an opt-in retro variant, Horsing Around (dithered horse, a tölting ASCII horse under a rising Eldur sun, Archivo + IBM Plex Mono), used only when asked for "retro Miðflokkurinn", "horsing around", "the dithered horse" or "the Hleri look".
---

# Ásýnd Miðflokksins

Samræmdu umbeðið efni ásýnd Miðflokksins. Skillinn geymir liti, letur og upprunaleg merki úr ásýndarpakka notandans, ásamt staðfestri notkun á midflokkurinn.is frá 8. október 2026.

## Fyrsta skref í hverju verkefni: athuga uppfærslu

Áður en þú lest aðrar tilvísanir eða byrjar á verkinu skaltu uppfæra skillið samkvæmt [uppfærsluleiðbeiningunum](references/updates.md). Þetta er skylda í hverju umhverfi, við hverja nýja virkjun skillsins, líka í nýju verkefni innan sama samtals; ekki fyrir hverja smáleiðréttingu í yfirstandandi verkefni.

- Ef þú getur keyrt Python: `python3 scripts/update_skill.py` í skillmöppunni. Skriftan prófar allar leiðir og segir með útgönguköða hvað á að gera næst.
- Ein misheppnuð slóð er ekki nóg til að gefast upp. Prófaðu allar leiðir í leiðbeiningunum; umhverfi loka oft á eina slóð en leyfa aðra.
- Ef ný útgáfa er sótt skaltu lesa SKILL.md og tilvísanir aftur úr henni áður en þú heldur áfram. Ef skillmappan er skrifvarin skaltu vinna eftir sannreyndu útgáfunni í tímabundnu möppunni og bjóða að setja skillið upp aftur.
- Ef engin leið virkar skaltu stöðva og segja notandanum frá því áður en framleiðsla hefst, með uppsettri útgáfu og villunum sem komu upp. Haltu aðeins áfram á eldri útgáfu með samþykki hans.

## Vinnuumhverfi — aðvörun í síma eða vafra

Skillinn er hugsaður fyrir vinnu í forriti á tölvu notandans (t.d. Claude Desktop, Claude Code eða ChatGPT desktop/Codex), þar sem upprunaskrár eru lesnar beint af disknum og unnar með FFmpeg og raunverulegum leturskrám. Metið umhverfið áður en framleiðsla hefst: ef notandi segist vera í síma eða vafra, eða ef þú hefur engan aðgang að skrám á tölvu notandans heldur aðeins viðhengi í samtali, skaltu vara við áður en þú byrjar.

- **Myndband:** Segðu að gæðin geti orðið verri en í tölvuforriti. Ástæðurnar eru raunverulegar en ekki sjálfgefnar: viðhengi hafa stærðarmörk (á claude.ai um 30 MB á skrá), svo notandi þarf oft að þjappa eða stytta upptöku áður en hún er send; myndavalið í sumum símum getur umbreytt eða þjappað myndbandi við sendingu; og útkomuna þarf að sækja aftur úr samtalinu. Ekki fullyrða að vafrinn sjálfur þjappi skrám við upphleðslu — það er ekki almennt rétt.
- **Grafík:** Í vafra eða síma er hún aðeins í lagi ef þú getur keyrt kóða og lesið leturskrár og merki úr assets/. Getirðu það ekki gildir [framleiðslureglan](#framleiðsluregla--samsett-grafík-ekki-myndlíkan): engin myndlíkansútgáfa.
- Orðaðu aðvörunina í einni eða tveimur setningum og mæltu með tölvuforriti. Ef notandi vill halda áfram skaltu vinna verkið, nota upprunalegu skrána óþjappaða ef hún er tiltæk, skoða upplausn, rammatíðni og bitahraða aðsendrar skrár með ffprobe og segja frá því ef hún er sjáanlega þjöppuð eða smækkuð. Ekki fullyrða að útkoman jafnist á við vinnslu á tölvu.

## Veldu réttan grunn

- Lestu [ásýndarreglurnar](references/identity.md) áður en þú hannar. Þar eru opinberar litareglur aðgreindar frá athugunum á vefnum og tillögum að útfærslu.
- Fyrir klippingu myndbanda og ræðubrota skaltu lesa [myndbandsverkhlutann](references/video.md). Þar eru leiðbeiningar um efnisval, klippingu, textun og yfirferð. Notaðu [Story-uppsetningu útvarpsviðtala með hljóðbylgju og litahalla](references/video.md#útvarpsviðtöl-í-story-ljósmynd-hljóðbylgja-og-titill) aðeins þegar notandinn biður um þá uppsetningu.
- Sjálfgefin textun klippa er **„veed-texti“**: lestu [orðbundnu textunarleiðbeiningarnar](references/veed-texti.md) — Poppins ExtraBold, grátt → hvítt eftir því sem orðin heyrast. Roboto-textun er aðeins notuð þegar notandi biður sérstaklega um hana.
- Fyrir myndir eða vefi skaltu lesa viðeigandi kafla í [miðlaleiðbeiningunum](references/media.md).
- Fyrir **blaðaklippu í Story** með auðkenndum greinartexta skaltu nota [blaðaklippusniðið](references/bladaklippa.md) og meðfylgjandi HTML-sniðmát. Það ræður umbroti og letri greinarinnar í þessu sniði.
- Fyrir aðrar samfélagsmiðlamyndir skaltu fyrst lesa [mynstrin](references/patterns.md): sjö uppsetningar sem flokkurinn notar í raun (fullyrðing, ljósmynd með fyrirsögn, fjölmiðlaframkoma, viðburður, tilvitnun, tölur, skýring), með mælingum og sameiginlegum hlutum.
- Fyrir auglýsingar, samfélagsmiðlamyndir og önnur spjöld með texta skaltu lesa [umbrotsleiðbeiningarnar](references/layout.md): stigveldi, flokkun með bilum, staðsetningu og yfirferð. Þær eru sjálfgefin byrjun, ekki skylda; þú mátt spyrja notandann eða skila tveimur útfærslum þegar uppsetningin er ekki augljós.
- Nákvæm stílgildi eru í [assets/tokens.json](assets/tokens.json). Vefstílar og staðbundnar leturvísanir eru í [assets/brand.css](assets/brand.css).
- Retro variant (opt-in, English reference): only when the user asks for "retro Miðflokkurinn", "horsing around", "the dithered horse" or "the Hleri look", read [horsing-around.md](references/horsing-around.md). The kit is in assets/horsing-around/.
- Þegar beðið er um flokksmerki skaltu velja raunverulegt merki úr [eignayfirlitinu](references/assets.md). Allar eignir eru innifaldar í skillinum; ekki byggja á því að upprunamappan sé áfram á sama stað.

## Kjarni ásýndarinnar

Nótt `#0f234c` er ríkjandi litur. Fönn `#ffffff` er hvítur. Sól `#dbb765` dregur fram lykilorð og áherslur; í grafík ber stærð áhersluna og Sól styður hana. Notaðu aðra liti samkvæmt hlutverkum þeirra í litaskjalinu.

Roboto er staðfest aðalletur núverandi vefs: Black/900 í aðalfyrirsögn, Bold/700 í kaflafyrirsögnum og Regular/400 í meginmáli. Blacker Pro Display Condensed Regular og Italic fylgja ásýndarpakkanum en eru ekki sjálfgefið fyrirsagnaletur á forsíðu vefsins.

Í samfélagsmiðlagrafík er skiptingin önnur og staðfest í birtu efni flokksins: Roboto Black í hástöfum fyrir fyrirsagnir og nöfn, Blacker Regular í há- og lágstöfum fyrir dagsetningar, stað, tilvitnanir, lýsingar og stakar setningar. Sjálfgefið færslusnið er 3:4 (1080 × 1440). Þetta er staðfest notkun, ekki regla úr opinberri handbók.

## Framleiðsluregla — samsett grafík, ekki myndlíkan

Þessi regla gildir um auglýsingar, veggspjöld, samfélagsmiðlamyndir, Story/Reel, titilspjöld og aðra grafík í nafni flokksins. Hún er krafa eiganda skillsins frá 12. október 2026, ekki ályktun um opinberu ásýndarhandbókina.

- Settu grafíkina saman úr aðskildum texta-, merkja-, forma- og ljósmyndalögum í umbrots- eða teiknitóli. Til dæmis má nota SVG, HTML/CSS með staðfestu leturhleðsluferli eða annað tól sem les raunverulegar leturskrár. Flyttu síðan út í umbeðið mynd- eða myndbandssnið.
- Aldrei láta myndlíkan búa til eða endurgera heila auglýsingu, uppsetningu, texta eða merki fyrir flokkinn. Ekki senda tilbúna samsetningu í gegnum myndlíkan til að „fínpússa“ hana. Beiðnir eins og „gerðu mynd“, „notaðu þessa mynd sem fyrirmynd“ eða „gerðu þetta flottara“ breyta ekki þessari framleiðslureglu.
- Settu nýjan texta flokksins með meðfylgjandi leturskrám. Fylgdu letri miðilsins þegar þú setur blaðagrein upp að nýju. Ef beðið er um merki skaltu velja rétta upprunaskrá úr assets/.
- Notaðu afhentar eða sannreyndar raunverulegar ljósmyndir og innifalda bakgrunna. Ekki búa til gerviljósmyndir af fólki, byggingum eða stöðum fyrir auglýsinguna. Ef mynd vantar skaltu nota einfaldan litaflöt eða biðja um mynd þegar hún er nauðsynleg.
- **Ljósmyndir af þingmönnum í grafík:** Notaðu aðeins skýra mynd í góðum gæðum. Athugaðu að sá hluti frumskrárinnar sem verður eftir við skurð nái að minnsta kosti birtingarstærð í báðar áttir án stækkunar. Skoðaðu andlitið í 100% stærð í útfluttu skránni. Ekki nota myndina ef hún er óskýr, pixluð eða með sýnilegum þjöppunargöllum. Leitaðu að betri frumskrá eða biddu um hana ef myndin er nauðsynleg. Ekki reyna að laga lélegt portrett með gervistækkun.
- Ef verkfærið getur aðeins búið til myndir með myndlíkani skaltu segja að það geti ekki framleitt fullbúna grafík samkvæmt skillinum. Bjóddu upp á texta og uppsetningarlýsingu eða, ef hægt er, samsetta SVG/HTML-skrá. Ekki afhenda myndlíkansútgáfu sem ásýndarsamræmt efni.
- Fyrir afhendingu skaltu staðfesta hvaða leturskrár og merkjaskrár voru raunverulega notaðar, skoða útflutta mynd og laga rangt letur, staðgengilsletur, aflöguð merki og ranga íslenska stafi. Geymdu breytanlega frumgerð með útflutningi svo leiðréttingar krefjist ekki myndsköpunar.

## Beiting

- Haltu umbeðnu innihaldi, sniði og umfangi. Bættu aðeins við flokksmerkjum, slagorðum og pólitískum skilaboðum að beiðni.
- **Í öllum myndböndum:** Engin grafík, merki, titlar, nöfn eða aukatexti nema notandinn biðji skýrt um það. Sjálfgefið er aðeins þetta: 9:16, [veed-texti](references/veed-texti.md), ræðumaður miðjaður með föstum skurði þar sem hæð upprunamyndarinnar passar í hæð rammans (engin innstækkun og engin höfuð- eða myndefnisrakning, sérstaklega ekki í þingmyndböndum) og flestar þagnir og hikorð fjarlægð. Nánar í [myndbandsverkhlutanum](references/video.md#sjálfgefið-útlit-ræðubrota).
- Hestmerkið og gyllta lárétta strikið fara aðeins inn ef notandinn biður sérstaklega um hvort atriði fyrir sig. Þetta á líka við um hvíta hestinn í dökkbláa hringnum og strikið fyrir ofan hann. Almenn beiðni um ásýnd flokksins, merki eða Story-snið nægir ekki.
- Ef notandinn biður um titil en gefur ekki orðalagið skaltu spyrja um það áður en titillinn er settur inn.
- Notaðu upprunaleg SVG eða PNG merki. Varðveittu hlutföll og liti. Ekki endurteikna hestinn, búa til xM með venjulegu letri eða láta myndlíkön endurgera merkin.
- Notaðu raunverulegar leturskrár og staðfestu íslensku stafina, þar á meðal Þ, þ, Ð, ð, Æ, æ, Ö og ö. Ekki herma eftir Blacker með Georgia eða Roboto með Arial og kalla það fulla samræmingu.
- Skjöl sem birtast inni í mynd eða myndbandi halda upprunalegu letri og útliti. Merktu umgjörðina, ekki frumheimildina.
- Skoðaðu lokaútkomu á raunverulegri birtingarstærð. Fyrir kyrrmynd skaltu líka fara yfir umbrotið samkvæmt [yfirferðinni í umbrotsleiðbeiningunum](references/layout.md#yfirferð-fyrir-afhendingu). Fyrir myndband skaltu skoða bæði inn- og útgang hreyfinga og mynd eftir að tímabundnir titlar hverfa.
- Fylgdu breytingum sem notandinn biður um í tilteknu verkefni. Gerðu einstaka ósk um lengd, staðsetningu eða merkingar ekki að nýrri almennri ásýndarreglu.

## Heimildir og viðhald

[Heimildaskráin](references/sources.md) segir hvaðan hver regla kemur. Litaskjal pakkans ræður nákvæmum vörumerkjalitum; vefurinn sýnir notkun. Við árekstur skaltu lýsa honum og fylgja nýjustu skýru fyrirmælum notandans. Ekki taka almenna WordPress-liti, viðbótaliti eða ósamræmi í aukahlutum vefsins upp sem nýja ásýnd.

Þegar beðið er um nýjustu ásýnd eða vefurinn hefur breyst skaltu endurstaðfesta viðeigandi atriði. Ekki þarf að endurskoða vefinn fyrir hverja venjulega framleiðslu úr þessum pakka.
