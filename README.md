# Blockbuster
Blockbuster ir vienam spēlētājam paredzēta loģiskā videospēle, kurā spēlētājam jāsakārto krītošie elementi, kas pazīstami kā „tetramino“, rindās uz spēles laukuma. Katru reizi, kad rinda tiek aizpildīta, tā pazūd, tādējādi saslēdzot visu, kas atrodas virs tās, un atbrīvojot vietu laukumā. Spēlētāja mērķis ir aizpildīt pēc iespējas vairāk rindu, pirms tetrimino, kas ar laiku krīt arvien straujāk, uzkrājas līdz spēles laukuma augšmalai. Tetramino var parādīties ar bumbu iekšā, un pēc tam, kad tie ir novietoti un aizpildījuši rindu, tie eksplodē nelielā rādiusā.

Spēle Blockbuster tika iedvesmota no spēles [Tetris](https://play.tetris.com/).

## Spēles mērķis, noteikumi un spēles cikls

### Spēles mērķis
Spēles galvenais mērķis ir iegūt pēc iespējas vairāk punktu, sakārtojot krītošās figūras pilnās horizontālās rindās un stratēģiski izmantojot figūrās iebūvētās bumbas, lai notīrītu laukumu.

### Spēles noteikumi
Spēlētājs pārvieto krītošās figūras pa kreisi, pa labi, pagriež tās un paātrina to kritienu, lai aizpildītu tukšās vietas spēles laukumā.
Kad horizontāla rinda ir pilnībā aizpildīta bez tukšumiem, tā pazūd, un spēlētājs saņem punktus. Dažās krītošajās figūrās atsevišķu bloku vietā ir bumbas. Kad tiek aizpildīta un nodzēsta rinda, kurā atrodas bumba, tā uzsprāgst, iznīcinot arī apkārtējos blokus (pat no nepilnām rindām) un piešķirot papildu punktus. Spēle beidzas brīdī, kad sakrautie bloki sasniedz spēles laukuma augšējo robežu un jauna figūra vairs nevar parādīties.

### Spēles cikls
1. **Figūras parādīšanās:** Laukuma augšpusē parādās nejauši izvēlēta figūra.
2. **Kustība un novietošana:** Spēlētājs vada figūru, līdz tā piezemējas uz  citiem blokiem.
3. **Rindu un sprādzienu pārbaude:** Spēle pārbauda vai ir izveidojusies pilna rinda. Ja rindā ir bumba, notiek sprādziens, kas iznīcina apkārtējos blokus.
4. **Punktu piešķiršana:** Tiek aprēķināti punkti par nodzēstajām rindām un uzspridzinātajiem blokiem un augstāk esošie bloki noslīd uz leju.
5. **Ātruma pieaugums:** Sasniedzot noteiktu punktu skaitu, figūru krišanas ātrums palielinās un cikls atkārtojas ar nākamo figūru.

## Vadība


| Darbība | Taustiņš | Rezultāts |
| --- | --- | --- |
| **Pārvietot pa kreisi** |  Kreisā bultiņa | Figūra pārvietojas par vienu soli pa kreisi. |
| **Pārvietot pa labi** |  Labā bultiņa | Figūra pārvietojas par vienu soli pa labi. |
| **Pagriezt figūru** | Augšējā bultiņa| Figūra pagriežas par 90 grādiem pulksteņrādītāja virzienā. |
| **Paātrināt kritienu** | Apakšējā bultiņa | Figūra krīt ātrāk uz leju (mīkstais kritiens). |
| **Tūlītējs kritiens** |  Space(Atstarpe) | Figūra nekavējoties nokrīt līdz pašai apakšai. |
| **Sākt / Atkārtoti sākt spēli** | Enter vai R | Sāk jaunu spēli vai atiestata laukumu pēc spēles beigām. |

## Spēles ekrāna makets

![Spēles ekrāna makets](Blockbuster.png)

## Spēles objekti un mehānikas
| Objekts | Uzdevums | Mijiedarbība |
| --- | --- | --- |