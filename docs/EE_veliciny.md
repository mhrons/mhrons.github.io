# Elektrotechnika pre stredné školy
Stránky **EE pre SŠ** sú vo výstavbe a prechodne slúžia ako záznam mojich príprav na výuku predmetov elektrotechniky. Jedinou kompletnou je zatiaľ kapitola "Úvod a elektrické veličiny". Prázdne kapitoly plánujem postupne vyplniť obsahom. Scany rukopisov plánujem zeditovať a matematické odvodenia doplním textovým výkladom.    

## Úvod
Asi nikto nepochybuje o tom, že teoretické vzdelanie je pre elektrotechnika potrebné a užitočné. Získať ho však nie je ľahké. Štúdium znamená vydať sa do neznámeho sveta poznania po ceste, ktorá je namáhavá a dlhá. Na jej začiatku je len práca a cieľ v nedohľadne. Spočiatku budete mať pocit, že ste vošli do tmavého tunela. Svetlo za Vami už zaniklo, ale pred Vami stále iba tma. Zmietate sa v pochybnostiach, či by nebolo lepšie vrátiť sa. Ako dlho ešte bude trvať táto tmavá neistota? V najvyšší čas sa ďaleko pred Vami zjaví prvé svetlo: "Pochopil(a) som niečo dovtedy nevídané, a to stálo za to!" V tej tme som sa správne zorientoval(a)! Nové svetlo už viac nezhasne: ***Čo raz skutočne pochopíte, viac nezabudnete***. A vôbec Vám nevadí, že to svetlo ešte neznačí koniec tunela. Je trvalé, čím signalizuje, že prírodné (aj technické) vzťahy a zákony sa netreba učiť naspamäť: Zapadajú do seba jediným možným ***prirodzeným spôsobom***, ktorý po jeho pochopení viac nezabudnete. Radím Vám: Svoju pamäť si šetrite a rozum si trénujte! Na svetlo, za ktorým sa vydáte, síce nikdy celkom nedosiahnete, ale dokým za ním pôjdete, bude silnieť a dodá Vám novú energiu, istotu i zvedavosť súčasne. Pochopíte, že pôvodne tmavý tunel je vlastne nový široký priestor, v ktorom sa orientujeme inak, ako sme boli doposiaľ zvyknutí: nestačí nám zrak ani pamäť, pre orientáciu je nevyhnutné používať novo-objavené vzťahy. Vzápätí budete chcieť preskúmať aj dosiaľ neznáme priestory. Nadobudnete pocit radosti z objavovania nového, pocit slobody v práci a osobnú rovnováhu nedzi sebavedomím a pokorou. Nech sa páči, vstúpte! Kto sa nezľakne a vydrží, ten neoľutuje.  

***Cieľom*** tohoto učebného textu je vysvetliť vybrané časti z teórie elektrických obvodov a ich praktické aplikácie tak, aby ich mohli ***pochopiť a samostatne logicky odvodiť*** žiaci stredných škôl. Základom analýzy **lineárnych elektrických sietí sú** [Ohmov](https://mhrons.github.io/Elektrostatika/#ohmov-zakon) a [Kirchofove zákony](Elektrostatika/#kirchhofove-zakony). Najjednoduchšou (elementárnou) topológickou formou lineárnej elektrickej siete je **elektrický obvod** - sériovo zapojené, do jednoho okruhu uzavreté vetvy s aktívnymi a pasívnymi prvkami (tzv. dvojpólmi). Bežným zvykom však je, že pod "elektrickým obvodom" sa myslí aj zložitejšia elektrická sieť, obsahujúca aj uzly v zmysle I. Kirchoffovho zákona, tým pádom viacero okruhov. **Lineárne obvody v stacionárnom stave** obsahujú len jednosmerné zdroje napätia a prúdu (ich aktívne prvky) a pasívne prvky typu rezistor. Základnou vlastnosťou lineárnych obvodov je platnosť tzv. [princípu superpozície](https://mhrons.github.io/Elektrostatika/#princip-superpozicie). (Pomocou princípu superpozície možno aj overiť, či je obvod lineárny.) Princíp superpozície platí v lineárnych obvodoch nielen v stacionárnom, ale i **v dynamickom stave.** Vtedy majú zdroje obvodu časovo-premenné hodnoty napätia a prúdu. Prejavia sa tu nové vlastnosti obvodu, ktoré stelesňujú prvky kapacitor a induktor. Správanie týchto prvkov charakterizujú parametre [kapacita](https://mhrons.github.io/EE_zakony/#kapacita), [indukčnosť](https://mhrons.github.io/EE_zakony/#indukcnost). Elektrické vlastnosti kapacitora vyplývajú z [Coulombovho zákona](https://mhrons.github.io/EE_zakony/#coulombov-zakon), zatiaľ čo vlastnosti induktora vyplývajú z [Biot-Savartovho](https://mhrons.github.io/EE_zakony/#biot-savartov-zakon) a [Faradayovho](https://mhrons.github.io/EE_zakony/#faradayov-zakon) fyzikálnych zákonov. Lineárne obvody dynamicky analyzujeme tak, že k jednosmerným zdrojom pridáme časovo-premenné zdroje, riadené matematickými funkciami kosínus, sínus. Takéto funkcie nazývame harmonické: Superpozíciou harmonických časových funkcií t.j. ich váženým súčtom resp. ich lineárnou kombináciou možno "vyskladať" akýkoľvek informačný signál - jednak akýkoľvek signál periodicky sa opakujúci, ale aj akýkoľvek neperiodický signál(!). **Elektrodynamika** skúma správanie lineárnych obovdov obsahujúcich pasívne prvky typu rezistor, induktor, kapacitor s harmonicky-meniacim sa napätím a prúdom v čase. Dynamické vlastnosti lineárnych obvodov analyzujeme tak, že pre harmonický časový signál vo vstupnomn mieste obvodu (napätie vo vstupnom uzle alebo prúd vo vstupnej vete obvodu) hľadáme odozvu, ktorou je harmonický časový priebeh napätia alebo prúdu na inom (výstupnom) mieste obvodu. Možno dokázať, že **odozva lineárneho obvodu na harmonický budiaci signál je tiež harmonická časová funkcia s rovnakou frekvenciou, akú má budiaci signál.** To znamená, že pre odozvu treba vypočítať "len" amplitúdu a fázový posun odozvy pre danú frekvenciu. Keďže tieto hodnoty potrebujeme poznať v určitom intervale frekvencií, hovoríme o tzv. aplitúdovej a fázovej frekvenčnej odozve, resp. charakteristike skúmaného obvodu. Odozvu lineárneho obvodu na signál neharmonického časového priebehu potom zistíme aplikáciou princípu superpozície.   
Učebný text preferuje fyzikálny výklad elektrických javov s podporou matematického aparátu bez diferenciálneho počtu. Výnimky sú v kapitolách [Kapacita](https://mhrons.github.io/EE_zakony/#kapacita), [Indukčnosť](https://mhrons.github.io/EE_zakony/#indukcnost) a [Operačné siete](https://mhrons.github.io/OZ_siete/). Postup analýzy elektrických obvodov je vo všetkých kapitolách fyzikálne vysvetlený a logicky zdôvodnený. V núdzi poslúži učebný text i na samoštúdium, ale z motivačného hľadiska nenahradí výklad učiteľa. Dynamická analýza elektrických obvodov bez diferenciálneho počtu si vyžaduje zrozumiteľnú a pritom presnú formuláciu vzťahu medzi okamžitou hodnotou intenzitnej a extenzívnej fyzikálnej veličiny - napr. vzťah napätia a prúdu induktora.  
Každý fyzikálny model technického zariadenia je svojím spôsobom idealizovaný, a teda jeho matematická formulácia platí len pri špecifických podmienkach, ktoré treba v praxi rešpektovať. V prípade pasívnych lineárnych obvodov to platí pre analýzu prvkov rezistor, kapacitor, induktor. V aktívnych obvodoch pribudnú prvky operačný zosilňovač a linearizovaný model tranzistora. Najskôr popíšeme každý prvok osobitne, akoby bol ideálny. Uvedieme podmienky platnosti idealizovaného modelu. Potom ukážeme, že idealizované prvky vo vzájomných kombináciách dostatočne presne reprezentujú aj vlastnosti reálnych elektrických obvodov. ***Zásada primeranej zložitosti*** takýchto kombinácií si kladie za cieľ vytvoriť matematicky-minimalizovaný, a pritom technicky dostatočný fyzikálny model so známymi podmienkami platnosti.
***Hľadanie optimáleho kompromisu medzi zložitosťou a presnosťou fyzikálneho modelu je základnou pracovnou metódou inžiniera.***
Iba tak možno navrhovať technické zariadenia s potenciálom vysokej úžitkovej hodnoty a spoľahlivosti za akceptovateľnú výrobnú cenu.      

## Fyzikálne veličiny elektrotechniky
Fyzika modeluje prírodu matematickými prostriedkami a tie používajú premenné a konštanty, ktoré reprezentujú rôzne čísla. Fyzika povýšila matematické premenné na tzv. fyzikálne veličiny, ktoré popisujú prírodné objekty a ich stav dvoma údajmi:  

- reálnym číslom (niekedy komplexným - pozri fázor) vyjadrujúcim veľkosť, resp. kvantitatívnu mieru veličiny  
- fyzikálnou jednotkou vyjadrujúcou typ, resp. kvalitatívnu identitu veličiny.  

Oba údaje sú navzájom neodlúčiteľné, preto ich píšeme VŽDY SPOLOČNE a matematicky predstavujú súčin (veľkosť \* jednotka). Fyzikálna jednotka často v sebe obsahuje aj tzv. násobiteľ veľkosti: Je to skratka gréckeho slova, znamenajúca dekadické číslo. Ak týmto číslom vynásobíme predchádzajúce reálne číslo, vyjadríme tak veľkosť veličiny v jej základnej fyzikálnej jednotke, napr. 5km = 5*1000m = 5000m. Takýmto skratkovým zápisom sa šetrí písanie zbytočne dlhých čísel, väčšinou pozostávajúcich z opakujúcich sa núl. V elektrotechnike sa používajú najmä tieto dekadické násobitele:

- p = piko = 10^-12^
- n = nano = 10^-9^
- µ = mikro = 10^-6^
- m = mili = 10^-3^
- k = kilo = 10^3^
- M = Mega = 10^6^
- G = Giga = 10^9^
- T = Tera = 10^12^

Fyzikálna veličina môže byť buď:

- základná, ktorej význam definujeme fyzikálnym popisom, alebo  
- odvodená fyzikálnym zákonom zo základných veličín. Príslušný fyzikálny zákon je popísaný matematickým vzorcom, ktorého premenné sú fyzikálne veličiny, prípadne konštanty. Napr. silu definuje Newtonov pohybový zákon ako súčin hmotnosti a zrýchlenia. Hmotnosť je základnou fyzikálnou veličinou a zrýchlenie možno odvodiť zo základných veličín dĺžka a čas.   

Matematické premenné považujeme za nadmnožinu fyzikálnych veličín. Abstraktná matematika pracuje s veličinami bez fyzikálneho rozmeru. (Vystačí si s holými číslami.) Príkladom takej matematickej veličiny je uhol v radiánoch: Bezrozmerné číslo, ktorého fyzikálny význam si dokážeme predstaviť po jeho vynásobení fyzikálnou konštantou 1m, čím dostaneme dĺžku oblúka na jednotkovej kružnici, prislúchajúceho danému uhlu. (Porovnaj si vzorec na výpočet obvodu kružnice s "kruhovým" uhlom 2π.) Na rozdiel od matematickej veličiny, fyzikálna sa vždy vyjadruje veľkosťou aj fyzikálnou jednotkou.  
Elektrické veličiny sú podmnožinou fyzikálnych a častým javom je, že veľkosť elektrickej veličiny sa mení v čase. To, či je veličina konštantná alebo nie, je užitočné na prvý pohľad vidieť, a preto:

- Časovo-premenné elektrické veličiny označujeme malým písmenom napr. napätie u, prípadne ako funkciu času u(t). Typ písma môže byť tlačený alebo písaný.  
- Konštantné elektrické veličiny sa na rozlíšenie od premenných označujú tlačeným Veľkým Písmenom. (Príkladom konštanty sú parametre prvkov el. obvodu.) Vo výpočtoch ich kedykoľvek môžeme nahradiť ich číselnou hodnotou spolu s fyzikálnou jednotkou.  

Vizuálne rozlišovanie konštánt od časových premenných je užitočné. Elektrotechnila však používa aj také fyzikálne veličiny, ktorých značenie historicky pochádza z fyziky, a tá pravidlo veľkých a malých písmen nepozná. Prevzaté fyzikálne veličiny označujeme rovnako ako vo fyzike a takou veľkosťou písma, aby sme sa vyhli kolízii s inou veličinou (napr. konštantná frekvencia f versus sila F). Informáciu, či sa sila v priebehu času mení alebo nie, potom vložíme za názov premennej, napr: F(t) alebo F.

### Skalár a vektor  
Niektoré fyzikálne veličiny vyjadrujú okrem veľkosti aj smer, ktorým sa veličina "uberá" v priestore (t.j. v pravoúhlej súradnicovej sústave 2D alebo 3D). Typickým príkladom je rýchlosť. Takáto veličina sa nazýva ***vektor*** a jeho matematický význam je ***posunutie z bodu A do bodu B*** v priestore. Veľkosť vektora je rovná vzdialenosti oboch bodov a jeho smer reprezentuje priamka prechádzajúca cez oba body. Vektor možno bezo zmeny premiestniť kamkoľvek v priestore, ak rovnobežne zachováme jeho smer a nezmeníme jeho veľkosť. Takto môžeme východzí bod A umiestniť do počiatočného bodu 0 súradnej sústavy. Ak vektor zapíšeme iba pravoúhlymi súradnicami koncového bodu B, a priori tým predpokladáme, že začiatok posunutia je v bode 0. Veľkosť vektora potom vypočítame zo súradníc bodu B pomocou Pytagorovej vety. Ekvivalentne možno vektor zapísať aj tzv. sférickými súradnicami, t.j. pomocou uhla a veľkosti vektora. V 3-D priestore na to potrebujeme 2 uhly: Θ (Theta) je uhol kolmého priemetu spojnice 0-B do roviny x-y od osi x, Φ (Fí) je uhol spojnice 0-B nad jej kolmým priemetom do roviny x-y.  
Jednorozmerné veličiny vyjadrujúce len veľkosť (napr. dĺžka, hmotnosť) nazývame ***skaláry***.   
Fyzikálnou jednotkou násobíme veľkosť veličiny. V prípade vektora môžeme fyz. jednotkou alternatívne vynásobiť buď jeho veľkost, alebo všetky jeho pravoúhle súradnice.  
**Praktická poznámka:** Výpočty so skalármi sú zjavne jednoduchšie, ako s vektormi. Počítaniu s vektormi sa preto podľa možnosti vyhýbame: Ak sa smer vektora - napr. rýchlosti - nemení v čase, súradnicovú sústavu môžeme zvoliť resp. natočiť tak, aby jedna z jej osí (napr. os x) bola rovnobežná so smerom rýchlosti. Potom má vektor rýchlosti iba jedinú nenulovú súradnicovú zložku (x) a s touto ďalej pracujeme ako so skalárom.

### Fázor
V elektrodynamike sa často používajú harmonické časové signály reprezentované napätím u(t)=U\*cos(ω\*t) a obdobne prúdom i(t). Oba signály sa matematicky vyjadria goniometrickou funkciou kosínus alebo sínus. Súčin uhlovej rýchlosti a času (ω\*t) tvorí vstupný argument - uhol goniometrickej funkcie. Často potrebujeme násobiť alebo deliť celý harmonický signál iným harmonickým signálom, a to je pomocou reálnej algebry obtiažne (súčin goniom. funkcií) až nemožné (ich podiel).  
Fázor je komplexnou harmonickou funkciou: Reálnou zložkou fázora je pôvodný harmonický signál generovaný funkcioiu kosínus. Imaginárnou zložkou fázora je pôvodný signál fázovo posunutý o uhol -90°, resp. signál generovaný funkciou sínus rovnakej amplitúdy a argumentu, akú má reálna zložka fázora. Koncový bod fázora teda opisuje kružnicu v komplexnej rovine. Dôvodom používania fázorov v elektrodynamike je fakt, že ***násobenie a delenie komplexných harmonických signálov je triviálne jednoduché*** na rozdiel od násobenia a delenia reálnych harmonických signálov.  
Osobitným prípadom fázora je podiel dvoch harmonických signálov rovnakej frekvencie - napr. impedancia, admitancia, prenos dvojbrány. Tu sa nejedná o komplexnú funkciu času; takéto fázory závisia len od od parametrov obvodu a od uhlovej rýchlosti ω, ktoré sú konštantné.   
Matematicky je komplexné číslo príbuzné s dvojrozmerným vektorom: Obe majú zhodne definované operácie súčet, rozdiel, absolútna hodnota, avšak nie súčin a podiel. Názov fázor je odvodený z pojmu fázový vektor. V elektrických obvodoch je však fázor komplexnou reprezentáciou skalárnych veličín u(t), i(t), alebo ich podielu resp. súčinu. Preto v elektrických obvodoch považujeme fázor za komplexnú reprezentáciu skalára.  
<br>  
Ďalej uvádzame **fyzikálne veličiny, ktoré súvisia s analýzou elektrických obvodov**. Základné veličiny definujeme vysvetlením ich fyzikálneho významu a ostatné možno matematicky odvodiť zo základných pomocou príslušného fyzikálneho zákona. Názvy podkapitol jednotlivých veličín sú uvedené názvom veličiny a jej fyzikálnou jednotkou. (Fyzikálna jednotka tiež jednoznačne identifikuje veličinu.) Samostatné kapitoly sú venované elektrickým prvkom rezistor, kapacitor, induktor a tam sú vysvetlené a fyzikálne definované ich elektrické parametre. "Neelektrické" fyzikálne veličiny vysvetľujeme len do takej miery, aby sme mohli odvodiť elektrické veličiny od nich závislé. V prípadoch, keď úplné vysvetlenie neelektrickej veličiny presahuje rozsah tohoto textu, treba siahnuť po učebnici fyziky.   

### Dĺžka [m]
je základnou fyzikálnou veličinou. Môže byť konštantná (nemenní sa v čase), alebo premenná (napr. vzdialenosť pohybujúceho sa bodu od vzťažného miesta). Dĺžka nemusí byť výhradne mierou lineárneho útvaru, ale môže vyjdrovať napríklad dĺžku vodiča zvinutého do cievky a pod. (vtedy hovoríme o dĺžke trajektórie).  

- jednotka: 1 meter = 1m (základná jednotka v sústave SI)  
- typ: vektor
- označenie: l, (skratka z lat. longitudo), ale aj s, r, a, b, c, d atď. malé písmená z fyziky

### Čas [s]
je základnou fyzikálnou veličinou.  

- jednotka: 1 sekunda = 1s (základná jednotka v sústave SI)  
- typ: skalár
- označenie premennej: t  (z lat. tempus)
- označenie konštantného času: t~1~, t~2~,  a pod. (malé písmeno, alebo...pozri ďalej)  
- označenie časového intervalu: Δt, T (napr. T = perióda harmonického signálu)  

***POZOR:*** Symbolmi t, T sa označuje aj teplota!  

### Rýchlosť [m/s]
je fyzikálna veličina odvodená z dĺžky a z času. Vyjadruje pohybový stav telesa, resp. intenzitu zmeny polohy telesa v priebehu času: Ak sa teleso pohybuje rovnomerným priamočiarym pohybom (konštantnou rýchlosťou), potom v ľubovoľnom čase t stanovíme polohu telesa na priamke vzťahom s = v\*t . Dĺžka s je vzdialenosť telesa od bodu, v ktorom sa nachádzalo v čase t=0 a konštanta v je jeho rýchlosť. Ak naopak poznáme vzdialenosť Δs prejdenú telesom  za časový interval Δt, potom jeho priemernú rýchlosť počas tohoto intervalu vypočítame: v = Δs/Δt.  

- jednotka: 1m/s
- typ: vektor
- označenie: v (z lat. velocitas). Vždy používame malé písmeno, pretože V označuje objem. Časovo premennú rýchlosť označujeme v(t).

### Hmotnosť [kg]
je fundamentálnou mierou hmoty a fyzikálne vyjadruje mieru jej zotrvačnosti (inerciu). Vysveľujú to 2 Newtonove pohybové zákony, ktoré dávajú do vzťahu hmotnosť a silu: Podľa zákona zotrvačnosti zotrvá hmotné teleso v pokoji alebo v rovnomernom priamočiarom pohybe práve vtedy, ak naň nepôsobí sila. Veľkosť hmoty meriame fyzikálnou veličinou hmotnosť.  

- jednotka: 1 kilogram = 1kg (základnou jednotkou v sústave SI je 1kg, a nie 1g)
- typ: skalár
- označenie veličiny: m (z lat. moles; používame malé písmeno, keď M označuje moment sily)

### Sila [N]
je vektorová veličina odvodená z hmotnosti, dĺžky a času. Newtonov pohybový zákon sily definuje silu F jej pôsobením na teleso hmotnosti m: Teleso mení rýchlosť svojho pohybu zrýchlením a = F/m, pričom zrýchlenie je zmena rýchlosti telesa Δv za elementárny časový interval Δt. Elementárny časový interval Δt je tak malý, že počas neho sa sila "nestačí zmeniť", čiže F je konštantná počas Δt. Potom zrýchlenie interpretujeme vzťahom a = Δv/Δt a hovoríme, že počas intervalu Δt je pohyb telesa rovnomerne zrýchlený.  

- odvodenie: F = m\*a
- jednotka: 1 Newton = 1N = 1kg\*m\*s^-2^
- typ: vektor
- označenie: F (z lat. fortis; používame veľké písmeno, pretože f označuje frekvenciu.)

Podľa Newtonovho gravitačného zákona je tiažová sila G výsledkom vzájomného pôsobenia dvoch telies hmotností m a M, pričom veľkosť G je priamo úmerná súčinu hmotností m\*M. Znamená to, že *G* je priamo úmerná hmotnosti telesa m, a teda existuje konštanta úmernosti (pomenujme ju g) taká, že platí: G = m\*g. Ak by sme teleso m uvoľnili v určitej výške nad zemským povrchom, začne sa pohybovať voľným pádom, teda podľa zákona sily bude zrýchľovať zrýchlením g, ktoré nazývame gravitačné zrýchlenioe. V prípade gravitačného zákona sme tiež ukázali, že jeho príťazlivá sila G je kompatibilná so zákonom sily, ktorý silu definuje.  
Elektrickú silu medzi 2 nábojmi q, Q (pozri ďalej) popisuje Coulombov zákon matematicky podobne, ako gravitačný zákon popisuje príťažlivú silu 2 telies m, M. Rozdiel oproti gravitácii je len v tom, že elektrická sila môže byť nielen príťažlivá, ale aj odpudivá. (Zatiaľ čo hmotnosť je vždy kladná, elektrický náboj nadobúda obe znamienka.) Vektor el. sily teda môže mať aj odpudivú orientáciu, resp. v skalárnom tvare má odpudivá sila opačné znamienko, ako príťažlivá. Zhodnosť matematickej formulácie Coulombovho a gravitačného zákona dokazuje, že aj elektrická sila je kompatibilná s jej definíciou zákonom sily.   
Rýchlosť, zrýchlenie a sila sú intenzitné veličiny. Všetky 3 sú vektorové veličiny (majú veľkosť aj smer), a preto existujú 2 rôzne prejavy sily pôsobiacej na hmotné teleso:  

1. Ak vektory sily aj rýchlosti telesa majú zhodný smer, teleso zrýchľuje (a > 0) alebo spomaľuje (a < 0) a jeho pohyb ostane priamočiary.
2. V prípade rôznobežných smerov oboch vektorov sa bude meniť nielen veľkosť rýchlosti, ale aj jej smer.  

V prvom prípade vektor sily nemení pohybovú trajektóriu telesa, môže však zmeniť jeho orientáciu v danom smere. Ak je v 2. prípade vektor sily kolmý na vektor rýchlosti, vtedy sila mení len smer rýchlosťi, nie jej veľkosť. Ak je smer sily ***vždy*** kolmý na vektor rýchlosti a veľkosť sily je pritom konštantná, takáto sila zmení pôvodný pohyb telesa na kruhový a nazývame ju dostredivou silou. Veľkosť rýchlosti telesa sa nemení (tzv. obvodová rýchlosť kruhového pohybu) a smer rýchlosti sa mení "rovnomerne" vďaka konštantnej veľkosti dostredivej sily.    
  

### Frekvencia, uhlová rýchlosť [s^-1^]
Predstavme si rovnomerný pohyb bodu po kružnici, tzv. rovnomerný kruhový pohyb. Časový interval jednoho obehu bodu kružnicou sa nazýva perióda T. Počet obehov (cyklov) za jednotku času je frekvencia f, čiže platí T = 1/f. Uhlová rýchlosť je uhol prejdený sprievodičom pohybujúceho sa bodu po kružnici za jednotku času. Je teda intenzitou časovej zmeny uhla sprievodiča. Keďže uhol 1 cyklu je 2π radiánov a počet cyklov za 1 sekundu je frekvencia, uhol prejdený za 1s je súčinom týchto dvoch.  

- označenie frekvencie: f (lat. frequentia)
- odvodenie frekvencie: f = 1/T
- jednotka frekvencie: 1 Hertz = 1Hz = 1s^-1^
- označenie uhlovej rýchlosti: ω (malé grécke písmeno omega)
- odvodenie uhlovej rýchlosti: ω = 2π\*f = 2π/T
- jednotka uhlovej rýchlosti: 1 s^-1^
- typ oboch veličín: skalár

Názov Hertz bol jednotke frekvencie udelený na počesť nemeckého fyzika Heinricha Rudolfa Hertza, ktorý ako prvý uskutočnil bezdrôtový prenos informácie rádiovými vlnami. Experimentálne potvrdil teóriu šírenia elektromagnetických vĺn - tzv. Maxwellove rovnice.  

***Poznámka:*** Uhol je matematickou jednotkou bez fyzikálneho rozmeru. Tak frekvencia, ako aj uhlová rýchlosť majú spoločnú fyzikálnu jednotku s^-1^. Napriek tejto zhode je užitočné pri uhlovej rýchlosti písať jednotku rad/s namiesto  s^-1^ kvôli riziku zámeny jej hodnoty s frekvenciou (počet periód resp. cyklov) za sekundu). Keďže 1 perióda = 2π radiánov, uhlová rýchlosť má inú číselnú hodnotu, ako jej zodpovedajúca frekvencia.

### Energia, práca [J]
Energia je schopnosť konať prácu. Jedna forma energie sa môže práciu meniť na inú, teda práca dokáže akumulovať energiu. Hovoríme, že energia a práca sú extenzívne veličiny. Akumulovaná energia môže recipročne vykonať prácu.  
Ak konštantná sila F pôsobí na pohybujúce sa hmotné teleso v smere jeho pohybu (t.j. vektory sily a rýchlosti sú neustále rovnobežné), potom je vykonaná práca A rovná súčinu F\*s, kde s je vzdialenosť prejdená telesom. Práca je premena zdrojovej energie W na jej inú formu. Napríklad tepelná energia W, ktorá sa uvoľnila horením plynu, sa následne prácou A zmení na mechanickú energiu W~m~ a tepelnú energiu W~t~, pričom platí zákon zachovania energie: W = W~m~ + W~t~. Prácou nadobudnutá mechanická energia W~m~ môže byť buď kinetická, potenciálna, alebo súčet oboch.  

- označenie energie v elektrotechnike: W (Fyzika bežne označuje energiu symbolom E skratkou angl. slova Energy, ale v elektrotechnike je E intenzita elektrického poľa = sila elektrického poľa pôsobiaceho na náboj 1C - pozri Coulombov zákon.
- označenie práce: A (z nem. Arbeit, teda nie skratka z angl. slova Work, kvôli odlíšeniu práce od energie)
- odvodenie: A = F*s za predpokladu konštantnej sily na celej dráhe s
- vzťah energie a práce: W = A + W~t~ , pričom W~t~ je vedľajším produktom pracovnej premeny zdrojovej energie W (najčastejšie je W~t~ tepelná energia). Pri ideálnej pracovnej premene by platilo W = A (v technickej praxi nemožné).
- jednotka: 1 Joule = 1J = kg\*m^2^\*s^-2^ (odvodená zo zákl. jednotiek v SI)
- typ: skalár 

James Prescott Joule bol anglický fyzik 19.storočia, zakladateľ termodynamiky.  

***Poznámka:*** Dostredivá sila udeľujúca hmotnému telesu kruhový pohyb nespotrebúva energiu. Ovplyvňuje len tvar dráhy telesa a nie jej dĺžku, teda nevykonáva prácu.  

### Elektrický náboj [C]
je fundamentálnou mierou elektriny.

- jednotka: 1 Coulomb = 1C (v sústave SI odvodená z prúdu a času: 1C = 1A \* 1s)  
- typ: skalár
- označenie: Q, q  

Elementárny náboj elektrónu Q~e~=-1,602x10^-19^C, náboj protónu Q~p~=1,602x10^-19^C. Fyzikálna jednotka je pomenovaná na počeť francúzskeho fyzika 18. storočia Charlesa-Augustina de Coulomba, autora fyzikálneho zákona o vzájomnom silovom pôsobení elektricky-nabitých telies.

### Elektrický prúd [A]
Aj keď jednotka prúdu ampér patrí medzi základné fyzikálne jednotky v sústave SI, elektrický prúd je definovaný (t.j. odvodený!) ako množstvo elektrického náboja pretekajúceho vodičom za jednotku času. Je to intenzita toku náboja vodičom.  

- označenie veličiny: I, i
- odvodenie: Pri konštantnej intenzite toku náboja je množstvo pretečeného náboja vodičom priamo úmerné časovému intervalu a intenzite toku, počas ktorého tok sledujeme. Ak za časový interval Δt pretiekol vodičom náboj ΔQ, potom hodnota prúdu je I = ΔQ/Δt.  
- jednotka: 1 Ampér = 1A (základná jednotka v sústave SI)  
- typ: skalár

Fyzikálna jednotka je pomenovaná na počesť francúzskeho fyzika 18. storočia André-Marie Ampére, zakladateľa teórie elektromagnetizmu. Ako prvý popísal silu pôsobiacu na pohybujúci sa náboj v magnetickom poli (Ampérov záklon).

### Elektrické napätie [V]
"Mechanické" veličiny sila, energia, práca sme uviedli preto, aby sme mohli definovať veličinu elektrické napätie. Predstavme si elektrický dvojpól ako "blackbox" s dvoma el. kontaktami (pólmi), každý s rozdielnym elektrickým nábojom. Je zrejmé, že medzi nabitými pólmi dvojpólu existuje nenulová elektrická sila. Napätie medzi pólmi je práca, resp. energia W

- potrebná na "dobitie" dvojpólu o náboj 1C, t.j. na prenesenie 1C vodivou cestou medzi jeho pólmi proti existujúcej elektrickej sile danej celkovým nábojom dvojpólu, alebo
- ktorú dvojpól vykoná resp. vydá "vybitím sa" o náboj 1C, ktorý prenesie vodivou cestou medzi pólmi vlastnou elektrickou silou vyplývajúcou z jeho celkového náboja.  

Elektrické napätie sa ekvivalentne definuje ako rozdiel potenciálov medzi 2 pólmi trojpólu, pričom potenciál každého z jeho pólov 1 a 2 je rovný práci potrebnej na prenesenie náboja 1C zo vzťažného (nultého) pólu do daného pólu.  

- označenie: U, u, v angl. dokumentácii V (skratka Voltage)
- odvodenie: Elektrický dvojpól si reálne možno predstaviť ako [kapacitor](https://mhrons.github.io/L_C_skok/#kapacita). Náboj 1C je pomerne veľký a dobitie bežnej kapacity o takýto náboj by významne zmenilo elektrickú silu medzi pólmi kapacitora. V takom prípade by sa práca vykonaná na prenesenie prvého elektrónu (náboj = 1e) výrazne líšila od práce potrebnej na prenesenie posledného elektrónu. Aby sme sa tomu vyhli, prenesieme iba tak malé množstvo náboja ΔQ << 1C, pri ktorom sa práca na prenesenie jednotlivých elektrónov  zmení iba zanedbateľne málo oproti svojej priemernej hodnote. Napätie U dvojpólu potom definujeme pomocou energie ΔW potrebnej na prenesenie "malého" náboja ΔQ takto: U = ΔW/ΔQ .
- jednotka:  1V = 1J/1C = kg\*m^2^\*A^-1^s^-3^ 
- typ: skalár

Elektrické napätie sa často (najmä v angl. textoch) označuje pojmom elektromotorická sila. Tento pojem si však nezamieňajme s elektrickou silou. Je tam podobnosť názvov, pretože medzi oboma veličinami existuje príčinná súvislosť: Tak napätie, ako aj elektrická sila medzi 2 pólmi sú priamo úmerné náboju dvojpólu.

### Elektrický výkon [W]
je množstvo práce vykonané elektrickým zdrojom za jednotku času, teda intenzita práce. Elementárna práca vykonaná zdrojom je rovná súčinu jeho napätia U a "vytečeného" elementárneho náboja ΔQ. (Elementárny náboj je tak malý, aby sme jeho vybitím len zanedbateľne málo pozmenili napätie kapacitora, alebo chemického článku.) Príslušný elektrický výkon P je potom daný súčinom napätia zdroja a elektrického prúdu, pretože prúd je intenzita toku náboja.

- označenie: P, p
- odvodenie: P = U \* I
- jednotka: 1 Watt = 1W = J/s = kg\*m^2^\*s^-3^
- typ: skalár

Jednotka výkonu je pomenovaná na počesť škótskeho vynálezcu a inžiniera Jamesa Watta - samouka 18. storočia, ktorý významne zdokonalil parný stroj. Okrem iného je vynálezcom odstredivého regulátora výkonu parného stroja. Odstredivý regulátor sa donedávna používal aj v benzínových spaľovacích motoroch.
