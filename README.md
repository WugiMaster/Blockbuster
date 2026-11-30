# Blockbuster
Blockbuster ir vienam spēlētājam paredzēta loģiskā videospēle, kurā spēlētājam jāsakārto krītošie elementi, kas pazīstami kā „tetramino“, rindās uz spēles laukuma. Katru reizi, kad rinda tiek aizpildīta, tā pazūd, tādējādi saslēdzot visu, kas atrodas virs tās, un atbrīvojot vietu laukumā. Spēlētāja mērķis ir aizpildīt pēc iespējas vairāk rindu, pirms tetrimino, kas ar laiku krīt arvien straujāk, uzkrājas līdz spēles laukuma augšmalai. Tetramino var parādīties ar bumbu iekšā, un pēc tam, kad tie ir novietoti un aizpildījuši rindu, tie eksplodē nelielā rādiusā.

*Spēle Blockbuster tika iedvesmota no spēles [Tetris](https://play.tetris.com/).*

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

![Spēles ekrāna makets](images/Blockbuster.png)

## Spēles objekti un mehānikas
| Objekts | Uzdevums | Mijiedarbība |
| --- | --- | --- |
| **Tetramino(Ffgūra)** | To vada spēlētājs, lai aizpildītu rindas. | Krīt uz leju un nevar iziet ārpus laukuma vai iet cauri citiem blokiem. |
| **Novietotais blok**| Aizpilda vietu laukumā. | Aptur krītošo figūru. Pazūd, ja rinda ir pilna vai ja to skar sprādziens. |
| **Bumba** | Palīdz notīrīt laukumu. | Ir viens no figūras blokiem. Uzsprāgst, kad tiek nodzēsta tās rinda. |
| **Spēles laukums** | Vieta, kur krīt un krājas figūras. | Tā malas un apakša neļauj figūrai iziet ārā. |

### Sadursmes piemērs
Ja krītošā figūra nevar pakustēties uz leju, jo zem tās
ir cits bloks vai laukuma apakša, tā apstājas un paliek
laukumā. Tad spēle pārbauda pilnās rindas. Ja pilnā
rindā ir bumba, tā iznīcina blokus 3x3 šūnu laukumā
ap sevi. Pēc tam pilnā rinda pazūd, bloki virs tās
noslīd uz leju un parādās jauna figūra.

### Galvenās mehānikas
- Figūru pārvietošana un pagriešana.
- Figūru krišana, kas ar lielāko puktu skaitu kļūst ātrāka.
- Pilnu rindu dzēšana.
- Bumbu sprādzieni.
- Punktu skaitīšana.
## Tehniskais plān C++

### Nepieciešamie mainīgie
| Mainīgais | Datu tips | Uzdevums |
| --- | --- | --- |
| `board`| int | Glabā, kuras laukuma šūnas ir tukšas, aizņemtas vai ar bumbu. |
| `score` | int | Glabā spēlētāja punktus. |
| `fallSpeed` | float | Laiks sekundēsz pēc kura figūra nokrīt par vienu šūnu. |
| `gameOver`| bool | Parāda vai spēle ir beigusies. |

### Pseidokods figūras kritienam:

```text
JA figūra var pakustēties uz leju;
    pārvietot figūru par 1 šūnu uz leju
CITĀDI
    saglabāt figūru laukumā;
    pārbaudīt rindas un bumbas, pieskaitīt punktus
    izveidot jaunu figūru BET ja nav vietas, beigt spēli
```
## Minimālā spēlējamā versija un darba plāns

### MVP funkcijas
1. Spēles laukums un nejaušu figūru parādīšanās.
2. Figūru krišana, pārvietošana un pagriešana.
3. Sadursmes ar laukuma malām un blokiem.
4. Pilnu rindu dzēšana.
5. Bumbas un to sprādzieni **(?)**.
6. Spēles beigas un spēles sākšana no jauna.

### Darba posmi
| Posms | Darbs | Sasniedzamais rezultāts |
| --- | --- | --- |
| 1 | Laukuma un figūru izveide | Ekrānā redzams laukums un krītoša figūra. |
| 2 | Vadība un sadursmes | Figūru var vadīt, un tā pareizi apstājas. |
| 3 | Rindas, bumbas un punkti | Pilnas rindas pazūd, bumbas sprāgst un punkti mainās. |
| 4 | Spēles beigas  | Var izspēlēt pilnu spēli un sākt no jauna. |

### Papildu idejas vēlāk
- *Most important*   <p>**Figūras ātrums atkarība no punktu skaita.**</p>
- Skaņas efekti un mūzika.
- Labākā rezultāta saglabāšana.
 
## Pārbaudes plāns
| Sākuma stāvoklis | Spēlētāja darbība | Sagaidāmais rezultāts |
| --- | --- | --- |
| Figūra ir laukuma vidū(gaisā), blakus nav bloku. | Nospiež **kreiso** bultiņu vienu reizi. | Figūra pārvietojas par 1 šūnu pa **kreisi**. |
| Figūra pieskaras **kreisajai** malai. | Nospiež **kreiso** bultiņu. | Figūra **neiziet** ārpus laukuma. |
| Rindā trūkst 1 bloka, un šajā rindā ir **bumba**. | Ar figūru **aizpilda tukšo vietu**. | **Bumba uzsprāgst**, rinda pazūd un tiek pieskaitīti punkti. |
| Spēle ir **beigusies**. | **Nospiež R**. | **Sākas jauna spēle** ar tukšu laukumu un 0 punktiem. |

## Avoti
- [Tetris oficiālā spēle](https://play.tetris.com/)
- [Tetris Vikipēdijā](https://en.wikipedia.org/wiki/Tetris)
- [Par README.md failu (GeeksforGeeks)](https://www.geeksforgeeks.org/git/what-is-readme-md-file/)

## Autors

- **GitHub:** [WugiMaster](https://github.com/WugiMaster)
- **Name:** [Kirills Aļohins](https://www.lazertags.lv/player/61090)
- **Steam:** [Viktor ********](http://justno.com/)