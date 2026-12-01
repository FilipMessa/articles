# CodeCon Žilina 2026: môj prvý raz

Na [CodeCon do Žiliny](https://www.codecon.sk/zilina/) som išiel prvýkrát. Mal som to blízko, vstup bol zadarmo a bol som zvedavý. Na vývojárskych akciách mám rád ten moment, keď niekto na pódiu začne hovoriť o probléme, ktorý práve riešim aj ja. Niekedy je o krok ďalej a mne napadne, čo by som mohol skúsiť. Inokedy sa na tú istú vec pozrie celkom inak.

![Nová synagóga v Žiline s plagátom CodeConu pri vchode.](./photos/new-synagogue.jpg)

Prvá prednáška, na ktorú som išiel, však nebola o kóde. [Martin Šustek](https://www.codecon.sk/zilina/?open=modal-people-martin-sustek-3#speakers) mal hovoriť o vedení ľudí a ja som mal trochu obavy. Už som si predstavoval naspeedovaného kouča, ktorý zo mňa bude dolovať nadšenie.

## Martin Šustek – Rozvoj ľudí, tréning lídrov, budovanie tímov

Martin ma prekvapil tým, ako ľudsky a s akou pokorou o vedení tímu rozprával. Pripomenul mi, že ľudí pri práci motivujú rôzne veci a že ani od seba, ani od kolegov nemá zmysel čakať dokonalosť.

Pri počúvaní som si spomenul na jeden ticket. Kritizoval som stav, v akom prešiel ďalej, a pomenoval som, aký to malo dôsledok. Povedal som aj to, že za to nesiem časť zodpovednosti. Veď ten ticket prešiel aj cezo mňa. Navrhol som úpravu postupu a tú sme potom aj zaviedli.

Hoci moja výhrada smerovala k výsledku práce, kolega ju vnímal aj osobne. Práve na tento rozdiel som pri Martinovi myslel. Keď dávam spätnú väzbu, mne môže byť jasné, že hovorím o stave ticketu. Človeku na druhej strane to môže vyznieť inak.

Odfotil som si aj slajd s tromi knihami, ku ktorým by som sa rád vrátil – *Extreme Ownership*, *Leadership Strategy and Tactics* a *About Face*.

![Slajd s obálkami kníh Extreme Ownership, Leadership Strategy and Tactics a About Face, pod ním Martin Šustek.](./photos/sustek-books.jpg)

## Peter Hraška – Tri prompty pre Popolušku: a kto jej skontroluje kód?

Na CodeCone boli tri pódiá a kopec partnerských stánkov. Nová synagóga, v ktorej boli dve z nich, je krásna budova, hoci na Titans Stage bolo na môj vkus trochu hlučno. Práve tam mal [Peter Hraška](https://www.codecon.sk/zilina/?open=modal-people-peter-hraska#speakers) svoj *lightning talk*.

Aj pri krátkej prednáške si dal záležať na scenári a na tom, ako bude prezentácia vyzerať. Podal ju s humorom, zapájal publikum a na záver pre nás pripravil dokonca aj počítačovú hru. Už samotnou formou prednášky podľa mňa ukázal, že pri práci s AI nás často limituje vlastná predstavivosť.

Medzi odbornými prednáškami mi takáto hravá chvíľa dobre padla. Vďaka, Peter.

## Angela Micheli – Od funkcií k hodnote: Prečo zákazníci zostávajú, odchádzajú alebo rastú - a čo s tým robiť

[Angela](https://www.codecon.sk/zilina/?open=modal-people-angela-micheli#speakers) prednášala v kaviarni. Bol to malý priestor a keď človek prišiel neskôr, už sa ťažko dostával dnu.

Keď sa spýtala, komu vlastne svojím produktom vieme pomôcť, spomenul som si na jeden projekt. Rozhodli sme sa rozšíriť okruh zákazníkov a postupne sme sa snažili vyhovieť toľkým rôznym potrebám, až sme stratili zo zreteľa, čí problém vlastne riešime. Nakoniec sme sa dostali do slepej uličky.

Až na tejto prednáške som zistil, že *customer success* je samostatná disciplína. Angela predstavila desať princípov a na záver ich zhrnula do piatich otázok, ktoré si viem položiť aj ako vývojár.

1. Komu viem svojou prácou skutočne pomôcť?
2. Čo chce ten človek dosiahnuť a ako ho k tomu priblížim?
3. S kým sa delím o zodpovednosť za výsledok?
4. Ako rýchlo zákazník pocíti prvý prínos a dokáže ho aj sám vidieť?
5. Podľa čoho spoznám, že mu to pomáha? Čo viem zmerať?

![Angela Micheli na pódiu pod slajdom „5 principles: where AI can help“.](./photos/micheli-five-principles.jpg)

So štvrtou otázkou sa mi spája *first value fast*. Keď vyvíjam novú funkciu, ako skoro s ňou zákazník dokáže vyriešiť niečo, na čom mu záleží? Čím skôr si to s ním overím, tým lepšiu predstavu mám o tom, čomu sa oplatí venovať ďalej.

## Juraj Onuška – Tokeny pod kontrolou - Optimalizácia spotreby tokenov pomocou Headroom

Na prednáške o šetrení tokenov ma najviac zaujal test, v ktorom ich spotreba **stúpla o 129 %**. Úloha trvala 2,5-krát dlhšie, no účet bol nakoniec **o 21 % nižší**. [Juraj](https://www.codecon.sk/zilina/?open=modal-people-juraj-onuska#speakers) totiž čítanie veľkých súborov zveril lacnejšiemu modelu. Hlavný agent od neho dostal už len odpoveď.

![Juraj Onuška pri slajde, ktorý zhŕňa jeho verziu shuntu od Spotify: −21 % nákladov, +129 % tokenov, 2,5-krát dlhší čas.](./photos/onuska-results.jpg)

Páčilo sa mi, ako sa k tomuto riešeniu dopracoval. Porovnal úspory, ktoré uvádzajú autori rôznych nástrojov, s tým, čo namerali iní. Najviac mu sedel prístup, ktorý Spotify používa v plugine [*shunt*](https://github.com/spotify/portal-ai-plugins/blob/main/plugins/shunt/README.md). Juraj si postavil vlastnú verziu, ktorá sa zaobíde bez služby Portal.

Pri jeho výsledkoch mi napadla celkom praktická otázka. Pri ktorej úlohe mi stojí za to čakať dlhšie, ak za jej dokončenie zaplatím menej?

Cez Slido som sa Juraja opýtal aj na *Code Mode*. Je to experimentálna funkcia v Claude Code, ktorú si treba zapnúť. Claude v tomto režime dokáže napísať krátky JavaScript, ktorý zavolá viacero nástrojov v jednom kroku. Môže napríklad prehľadať repozitár, vyfiltrovať nálezy a do kontextu si vrátiť len tie riadky, ktoré potrebuje. Práve na takýchto medzivýsledkoch sa dajú ušetriť tokeny.

Juraj v tom pri programovaní vidí potenciál. Pri úlohách mimo kódu by podľa neho mohol byť tento režim kontraproduktívny. O Code Mode som vedel už pred konferenciou, ale až jeho odpoveď ma inšpirovala vyskúšať si ho. Teraz ho testujem na vlastných úlohách.

## Ondrej Proksa – Firemné know-how ako MCP: kontext engine, ktorý v Muzikeri pomáha pri kóde, analýze aj biznis rozhodnutiach

Na prednášku [Ondreja Proksu](https://www.codecon.sk/zilina/?open=modal-people-ondrej-proksa-3#speakers) som sa presunul na Siemens Healthineers Stage do neďalekého bábkového divadla. Ten priestor sa mi veľmi páčil. Ondrej ukázal tri spôsoby, ako v Muzikeri používajú AI – pri vývoji, pri práci s firemnými dátami a pri komunikácii so zákazníkmi.

### Od ticketu po pull request

V Muzikeri majú agentku Lili, ktorá vie prejsť od ticketu až po pull request. Človek sa zapája podľa toho, čo úloha vyžaduje a nakoľko si je Lili istá ďalším krokom. Skúšali jej nad repozitárom sprístupniť aj samostatnú znalostnú vrstvu. Keď pracovala priamo s repozitárom, dosahovala porovnateľné výsledky. Pri vývoji im teda zatiaľ stačí samotné repo a tím nemusí udržiavať nič navyše.

Ondrej ukázal aj code review, ktoré dostalo dve hviezdičky z piatich. Lili opätovne upozornila na problém, ktorý jej autor zmeny už vysvetlil. Súvisiaci kód bol v inom repozitári a ona si vysvetlenie nemala ako overiť. Tím preto pri review sprístupnil na čítanie aj repozitáre spojené s rovnakým ticketom. A keď si Lili ani potom nevie niečo overiť, má sa autora opýtať.

### Aká bola včera hrubá marža?

Podľa Ondrejovho konferenčného profilu pôsobí Muziker v 50 krajinách a prevádzkuje 45 domén. Kedysi si na otázky o predaji museli písať dlhé SQL dopyty ručne. Dnes sa môžu opýtať agenta, ktorý pristupuje k dátam v ClickHouse cez MCP.

Ondrej to ukázal na zdanlivo jednoduchej otázke o včerajšej hrubej marži. Len v tabuľke predajov mali štyri stĺpce so slovom `margin` v názve. Ak agent vyberie nesprávny, dopyt bez chyby vráti číslo. Lenže vypočíta inú maržu, než na akú sa človek pýtal.

![Ondrej Proksa pri slajde „Aká bola včera hrubá marža?“ so štyrmi stĺpcami so slovom margin zo 135.](./photos/proksa-gross-margin.jpg)

Práve tu ma zaujalo, čo agent dostáva spolu s dátami. MCP vrstva mu napovie, ktorý stĺpec v Muzikeri používajú pre hrubú maržu, a upozorní ho, že bežný filter tržieb vynecháva pokladničné doklady. Takéto usmernenia pridávali postupne podľa chýb, na ktoré pri používaní narazili. V ukážke agent uviedol hrubú maržu aj s pokladničnými dokladmi a pre porovnanie pridal výsledok bez nich.

### Ako odpovedajú zákazníkom

Pri zákazníckych otázkach sa im osvedčili embeddingy. Pomocou nich chatbot nájde vo FAQ alebo medzi otázkami, na ktoré už odpovedala podpora, aj takú, ktorú zákazník položil inými slovami. Pri hľadaní produktov im v testoch vyšiel lepšie fulltext cez BM25. Model preloží zákazníkov opis na vyhľadávací dopyt, ktorý zohľadní napríklad značku, cenu či dostupnosť.

Jedno z pravidiel na slajde znelo „Nič sa potichu nezahodí“. Ak vyhľadávanie nevie použiť niektorý filter, spolu s výsledkami vráti agentovi informáciu, ktorý filter vynechalo a prečo. Keď potom agent odpovedá zákazníkovi, vie, ktorú požiadavku vyhľadávanie nezohľadnilo.

Na Ondrejovej prednáške sa mi páčilo, že ukázal aj to, ako k týmto riešeniam postupne dospeli. A ako sám poznamenal, takto to v Muzikeri robia dnes. Zajtra to už môže vyzerať inak.

## Pavel „Michal“ Pavlásek – Využitie lokálnych LLM modelov pre podporu vývoja a projektov zákazníkov

Moje skúsenosti s lokálnymi modelmi sa zatiaľ zmestia do jednej vety. Na notebooku som si rozbehal Ollamu, vyskúšal si model a tam som skončil. Aj preto som ocenil, koľko práce si [Michal](https://www.codecon.sk/zilina/?open=modal-people-pavel-michal-pavlasek#speakers) dal s ich porovnaním.

Do testovania zahrnul 37 modelov a šesť zariadení, od Raspberry Pi po produkčný server. Súčasťou boli programátorské úlohy aj práca so slovenčinou. Vyše 1 300 odpovedí prešlo ručným hodnotením. Mňa potešila aj jedna drobnosť. Michal zobral názov súboru s modelom a rozobral ho po častiach. Napríklad `35B-A3B` znamená, že model má 35 miliárd parametrov a pri generovaní jedného tokenu využíva približne tri miliardy. Podobné označenia som pri sťahovaní modelov vídal, len som si doteraz nenašiel čas zistiť, čo znamenajú.

![Michal pri slajde, ktorý rozoberá názov súboru unsloth/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf po častiach.](./photos/pavlasek-model-name.jpg)

Pri vývoji používam Claude Code cez predplatné. Ak by som postavil zákaznícku aplikáciu, ktorá volá Claude cez API, jej prevádzka by sa účtovala samostatne podľa spotreby. Tam už riešim, koľko bude služba stáť, čo sa s aplikáciou stane pri výpadku API a ktoré dáta klienta môžem poslať do cloudu.

Podľa Michala cloud väčšinou vyjde lacnejšie, najmä ak by som kvôli väčšiemu modelu musel kupovať vlastné železo. Aj tak mi lokálny model dáva zmysel ako poistka. Keď sa ku Claude Code nedostanem, kód viem stále písať aj sám. S LLM však pracujem oveľa efektívnejšie. Rád by som si na vlastnom notebooku vyskúšal, pri ktorých úlohách mi lokálny model pomôže udržať pracovné tempo.

## O rok zas

Domov zo Žiliny som odchádzal milo prekvapený. Aj po celom dni prednášok ma nabilo vidieť pokope toľko ľudí, ktorých táto práca baví tak ako mňa.

Ďakujem organizátorom, že CodeCon v Žiline pripravili, sponzorom za podporu a všetkým, ktorí prednášali, za to, že sa s nami podelili o svoje myšlienky, prístupy aj konkrétne riešenia. O rok prídem zas.
