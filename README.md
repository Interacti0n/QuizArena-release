# QuizArena · Veď si si to sám vybral! 2

Slovenský párty kvíz pre **2 až 8 tímov**. Otázky vidia všetci na spoločnej obrazovke. Moderátor ovláda hru z mobilu alebo z počítača. Stačí domáca sieť, hra funguje aj bez internetu.

### Stiahnuť verziu 2.4.0

**Odveta (18+)** prináša 75 ťažších otázok na rovnakých 15 tém. V každom kole má každý z piatich autorov jednu tému. V menu hľadaj červenú kartu s číslom **2** a nápisom **Odveta s ťažšími otázkami**.

| Počítač | Stiahnuť hru | Veľkosť |
| --- | --- | ---: |
| Windows 10 alebo 11 · Intel a AMD, x64 | [QuizArena.exe](https://github.com/Interacti0n/QuizArena-release/releases/download/v2.4.0/QuizArena.exe) | 39,6 MiB |
| Linux · Intel a AMD, x86_64 | [QuizArena pre Linux x64](https://github.com/Interacti0n/QuizArena-release/releases/download/v2.4.0/QuizArena-v2.4.0-linux-x64.tar.gz) | 48,5 MiB |
| Linux · ARM, aarch64 | [QuizArena pre Linux ARM64](https://github.com/Interacti0n/QuizArena-release/releases/download/v2.4.0/QuizArena-v2.4.0-linux-arm64.tar.gz) | 47,8 MiB |

[Poznámky k vydaniu](https://github.com/Interacti0n/QuizArena-release/releases/tag/v2.4.0) · [Kontrolné súčty SHA-256](SHA256SUMS.txt) · [Ako skontrolovať stiahnutú hru](#overenie)

Na stiahnutie ani hranie nepotrebuješ účet na GitHube. Node.js je už súčasťou hry. GitHub automaticky pridáva aj archívy „Source code“. V tomto repozitári obsahujú návod, kontrolné súčty a obrázky. Na hranie použi súbor z tabuľky.

![Výber z piatich kvízov na počítači](media/edicie.jpg)

## Čo si zahráme?

**Veď si si to sám vybral! 2** má tri kolá po 25 otázok. Priprav si papier a pero pre každý tím.

| Kolo | Témy |
| --- | --- |
| Vraj to bolo ľahké | Gastronómia, stolný tenis, Trnava a okolie, technická podpora a F1 |
| Kto sem toto doboha dal? | Severná Európa, gastroenterológia, šibačka, curling a katastrofy |
| Už sa nehlásim k svojej téme | Volejbal, atletika, herečky z filmov pre dospelých, letectvo a vesmír |

Vo finále **Jeden z vás zase ojebáva** si každý tím najprv zapíše tajnú stávku. Z piatich výpovedí potom háda krajinu a číslo klamára. Za obe správne odpovede získa celú stávku, za samotnú krajinu polovicu zaokrúhlenú nadol. Ak trafí iba klamára, skóre sa nemení. Pri dvoch chybách tím stávku stratí. Na remízu sú pripravené štyri rozstrely.

![Prvé kolo Odvety s názvom Vraj to bolo ľahké](media/odveta.jpg)

### Ako funguje krádež?

Raz za kolo si môže tím **iba vo vlastnom ťahu** pred výberom políčka vybrať súpera. Moderátor klikne na **Krádež** a označí ho. Hra ponúkne len voľných súperov, ktorí ešte v tomto kole prídu na rad.

Keď príde na rad vybraný súper, súboj sa spustí automaticky. Súper vyberá políčko a zlodej odpovedá bez možností. Ak trafí, získa celú základnú hodnotu otázky. Ak sa pomýli, body dostane súper. Aj ten môže pred výberom políčka cez **Naplánovať** vybrať cieľ vlastnej krádeže.

### Ďalšie edície

[Pôvodnú edíciu **Veď si si to sám vybral!**](media/sam-vybral.jpg) nájdeš pod modrým astronautom. Má vlastné otázky, finále aj uloženú partiu.

**Šak to viem! – Po desiatej** je kvíz pre dospelých. V troch kolách je 75 otázok. Moderátor má k dispozícii aj 30 náhradných otázok. Po treťom kole príde finále s tajnými stávkami na papieri. Pri remíze rozhodne rozstrel.

| Kolo | Čo vás čaká |
| --- | --- |
| Ticho, už to začína! | Filmy a seriály podľa čudných opisov deja, hereckých trojíc, emoji a hlášok |
| Mami, ešte päť minút! | Hry, hity, filmy a internet, keď sa ešte napaľovali cédečká |
| Na čo si zas myslel? | Dvojzmysly s prekvapivo slušnými odpoveďami |

V tom istom súbore sú aj **Silvester 2026** a rodinné **Vianoce 2026**. Každú partiu môžeš uložiť a dohrať samostatne.

![Prvé kolo edície Po desiatej](media/po-desiatej.jpg)

## Ako začať

Pri aktualizácii hru najprv vypni a zálohuj si uložené partie. Vo Windows vymeň iba súbor EXE a ponechaj priečinok `.local`. Na Linuxe rozbaľ nový archív. Uložené hry sú oddelené od programu.

**Windows.** Ulož `QuizArena.exe` do vlastného zapisovateľného priečinka a spusti ho dvojklikom. Hra používa .NET Framework 4.7.2 alebo novší a Microsoft Edge WebView2. Ak sa WebView2 nedá spustiť, hra ponúkne otvorenie TV v bežnom prehliadači. Hru ukončíš zatvorením okna alebo cez **Alt + F4**.

**Linux.** Architektúru zistíš príkazom `uname -m`. Rozbaľ archív, otvor terminál v rozbalenom priečinku a spusti `./QuizArena`. Ak po kopírovaní chýba právo na spustenie, vrátiš ho cez `chmod +x QuizArena`. Použi bežný používateľský účet. Hra vyžaduje glibc 2.28+, libstdc++ 6.0.25+ a libatomic.so.1. Nechaj terminál otvorený, hru v ňom ukončíš cez **Ctrl + C**.

1. Na počítači sa zobrazí QR kód. Ak sa na Linuxe prehliadač neotvorí, použi adresu z terminálu, zvyčajne `http://127.0.0.1:5197/show/start`.
2. Klikni na **Ovládať z počítača** alebo pripoj mobil k rovnakej domácej Wi-Fi a naskenuj kód. Pri párovaní potvrď mobil, iba ak sa štyri číslice na oboch obrazovkách zhodujú.
3. Na karte **Veď si si to sám vybral! 2** klikni na **Hrať**, pridaj tímy a spusti hru. Na TV premietaj iba obraz pre hráčov. Moderátor vidí aj odpovede.

<a id="overenie"></a>
## Ako si overiť súbor

Súbory vydania nemajú digitálny podpis vydavateľa. Pri spustení EXE môže Windows SmartScreen zobraziť upozornenie. Ochranu počítača nechaj zapnutú. Stiahnutý súbor môžeš skontrolovať aj cez Microsoft Defender alebo svoj antivírus.

**Windows PowerShell** v priečinku so stiahnutou hrou

```powershell
Get-FileHash -Algorithm SHA256 .\QuizArena.exe
```

**Linux** pred rozbalením, podľa svojho procesora

```sh
sha256sum QuizArena-v2.4.0-linux-x64.tar.gz
```

Na ARM64 nahraď `x64` za `arm64`. Porovnaj celý výsledok s [kontrolným súčtom pre svoj súbor](SHA256SUMS.txt). Ak sa líši, súbor nespúšťaj. Zhoda potvrdzuje, že máš rovnaký súbor ako vo vydaní. Sama osebe nedokazuje bezpečnosť programu.

## Čo hra robí na počítači

- Spustí miestny herný server. Predvolene počúva na porte TCP 5197 na všetkých IPv4 rozhraniach, aby sa mohli pripojiť mobil a TV. Iné zariadenia v sieti môžu vidieť obraz pre hráčov. Moderovanie z mobilu vyžaduje spárovanie.
- Hraj na dôveryhodnej domácej sieti. Ak sa firewall opýta, povoľ prístup len na súkromnej sieti. Port nesprístupňuj cez internet.
- Vo Windows sa pri prvom spustení rozbalia súčasti hry vrátane `QuizArena.Server.exe`, knižníc WebView2 a licencií do `%LOCALAPPDATA%\QuizArena`. Hra pred použitím overuje ich kontrolné súčty. Postup sa ukladá do priečinka `.local` pri EXE.
- Na Linuxe sa postup ukladá do `~/.local/share/quizarena` alebo `$XDG_DATA_HOME/quizarena`. Návod a licencie zobrazíš aj cez `./QuizArena --manual` a `./QuizArena --licenses`.
- Názvy tímov, skóre a hlášky zostávajú v uloženej hre na počítači. Pri hraní u kamaráta s tým počítaj. Odkazy na zdroje otázok vedú na externé stránky a otvoríš ich podľa potreby.

## Čo sme otestovali vo verzii 2.4.0

- Prešlo všetkých 176 automatických testov. Na Linuxe x64 aj na hernom serveri pre Windows pod Wine prešla celá nová edícia vrátane stávok, finále a štyroch rozstrelov.
- Na Linuxe x64 sme v prehliadači overili všetky štyri výsledky finále aj obnovenie rozpísaných stávok. Vyskúšali sme aj naplánovanie viacerých krádeží, opätovné pripojenie moderátora a pridelenie bodov po úspešnej aj neúspešnej krádeži. Spustenie, uloženie a obnovenie hry sme preverili priamo na Linuxe x64 a v emulátore QEMU pre ARM64.
- Na Windows Serveri 2025 a Linuxe x64 aj ARM64 sme spustili balíky na príslušnej architektúre a načítali všetkých 75 otázok, päť výpovedí vo finále a štyri rozstrely. Na Windowse sme overili aj zobrazenie ovládacích prvkov párovania vo WebView2 a vypnutie servera po zatvorení okna.

[Výsledky testov týchto troch balíkov na GitHube](https://github.com/Interacti0n/QuizArena-release/actions/runs/53242222370)

Tento repozitár slúži na distribúciu hotových verzií. Zdrojový projekt zostáva súkromný. Autori a licencie pribalených hudobných ukážok sú dostupní v hre cez **Nastavenia → Hudobné ukážky a autori**.
