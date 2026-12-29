# S&P 500 indeksi hinnaliikumise prognoosimine masinõppe abil

**Autorid:** Toomas Pikk ja Karl Marcus Ende

**Õppeasutus:** Tartu Ülikool

**Õppeaine:** Masinõpe

## Projekti eesmärk

Projekti eesmärk on uurida, kas masinõppe abil on võimalik ennustada S&P 500 börsiindeksi järgmise kauplemispäeva hinnaliikumise suunda.

Uurime, kas ajaloolised hinnamuutused, trendinäitajad ja volatiilsus sisaldavad piisavalt informatsiooni tulevaste hinnaliikumiste ennustamiseks.

## Andmed

Projektis kasutame ajaloolisi S&P 500 indeksi sulgemishindu.

- Periood: 04.01.2010–14.05.2026
- Algandmestik: 4116 kauplemispäeva
- Sisendtunnuste arv: 13
- Testandmete arv: 593 vaatlust

Andmed pärinevad GitHubis avaldatud fikseeritud andmekoopiast.

[Andmete allikas](https://raw.githubusercontent.com/Julius-Valerius/cs289A-SSE-Composite-Quantitative-Trading/18ae19035d55b2c4138a792a1d1340acea8051e5/raw_data/GSPC_daily.csv)

## Metoodika

Projektis võrdleme kolme masinõppemudelit:

- Logistiline regressioon
- Otsustuspuu
- Random Forest

Masinõppemudeleid võrdleme kahe lihtsa baasmudeliga:

- Enamusklassi mudel
- Hinnaliikumise jätkumise mudel

Andmestik jagati kronoloogiliselt:

| Andmestik | Periood | Vaatluste arv |
|---|---|---:|
| Treening | 2010–2021 | 2970 |
| Valideerimine | 2022–2023 | 500 |
| Test | 2024–2026 | 593 |

Mudelite optimeerimiseks kasutame GridSearchCV meetodit ja ajaliselt järjestatud ristvalideerimist.

## Tulemused

Mudelite lõplikud tulemused testandmetel:

| Mudel | Ennustustäpsus | ROC-AUC |
|---|---:|---:|
| Enamusklass | 57,00% | 0,5000 |
| Hinnaliikumise jätkumine | 50,25% | 0,4928 |
| Logistiline regressioon | 57,00% | 0,4943 |
| Otsustuspuu | 55,14% | 0,4847 |
| Random Forest | 52,61% | 0,4853 |

Logistiline regressioon saavutas masinõppemudelitest kõrgeima ennustustäpsuse, kuid ei suutnud ületada enamusklassi baasmudelit.

## Tunnuste olulisus

Kõigi kolme masinõppemudeli puhul kuulusid viie kõige olulisema sisendtunnuse hulka ühe kauplemispäeva tootlus (ret_1) ja RSI indikaator (rsi_14).

## Turutingimuste analüüs

Võrdlesime mudelite ennustusvõimet erineva volatiilsuse ja hinnatrendidega turutingimustes.

Kuigi mudelite täpsus sõltus turutingimustest, ei saavutanud masinõppemudelid järjepidevat eelist lihtsamate baasmudelite ees.

## Järeldused

Projekti tulemused ei näidanud, et kasutatud ajalooliste hinnanäitajate ja masinõppemudelite põhjal oleks võimalik S&P 500 indeksi järgmise kauplemispäeva hinnaliikumise suunda usaldusväärselt ennustada.

Projekt näitas baasmudelite, korrektse andmete jagamise ning ülesobitumise analüüsi olulisust.

Tulemused ei välista teiste tunnuste, mudelite või ennustusperioodide kasutamisel paremate tulemuste saavutamist.

## Kasutatud tehnoloogiad

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## Projekti käivitamine

1. Laadi alla fail SP500_PROJEKT.ipynb.
2. Ava fail Google Colabis.
3. Vali Runtime menüüst Run all ehk Käita kõik.
4. Andmed laaditakse automaatselt alla ning analüüs käivitatakse.

[Kogu masinõppe analüüs](SP500_PROJEKT.ipynb)

## Tehisintellekti kasutamine

Projekti koostamisel kasutasime ChatGPT-d (OpenAI) toetava töövahendina projekti struktureerimisel, koodi koostamisel ja kontrollimisel ning tulemuste tõlgendamisel ja tekstide sõnastamisel.

Projekti metoodika põhineb masinõppekursusel omandatud teadmistel. Kood käivitati ja tulemusi kontrolliti Google Colabi keskkonnas. Projekti lõpliku sisu, tulemuste ja järelduste eest vastutavad töö autorid.
