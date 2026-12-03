# AHW Hub Control

AboutHardware utilīta Windows x64 un RSHTECH RSH-ST10C-6 desmit portu USB centrmezglam.

[Українська](README.uk.md) · Latviešu · [English](../README.md) · [Русский](README.ru.md)

**R11 — publiskās testēšanas versija, 2026. gada 3. decembris.** Atsevišķu portu barošanas vadība, USB savienojumu un ierīču nosaukumu uzraudzība, ierīču koks, Windows palaišanas un izslēgšanas profili.

## Uzstādīšana

1. Atrodiet AHW_HubControl_R11_Windows_x64.zip sadaļā [Releases](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/releases) vai [repozitorija failos](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/tree/main) un atarhivējiet.
2. Iegūstiet oriģinālo vhfilter.exe no [VirtualHere](https://www.virtualhere.com/node/4352), ievērojot tā lietošanas noteikumus. Tas nav iekļauts arhīvā. Novietojiet to blakus lietotnes EXE.
3. Palaidiet ar administratora tiesībām. Darbojošos filtru nepārinstalējiet. Vajadzības gadījumā instalējiet filtru un pārstartējiet datoru.
4. Pievienojiet centrmezglu, ieslēdziet vajadzīgos skārienjutīgos slēdžus un piešķiriet fiziskos portus: P01 — apakšējais, P10 — augšējais. Izmantojiet tukšu portu vai testeri, nevis aktīvu datu nesēju.

## Ierobežojumi

PPPS ON nozīmē kontrollera atļauju padot barošanu, nevis izmērītus 5 V. Faktiskais spriegums, strāva un slēdžu stāvoklis netiek mērīti. Skārienjutīgais slēdzis var bloķēt programmatūras komandu. Pārbaudītajā ierīcē pēc upstream USB barošanas zuduma tiek atjaunoti slēdžu iestatījumi. P09 nereaģēja uz programmatūras vadību, lai gan draiveris ziņoja par sekmīgu komandu; pirms automatizācijas pārbaudiet to. Iekšējie kaskādes porti ir izslēgti no vadības.

Publish profiles aktivizē Windows servisu un var nekavējoties piemērot palaišanas profilu. Disable profiles aptur automatizāciju. Loga aizvēršana neaptur servisu.

127 simulācijas testi izturēti; EXE nav parakstīts, R11 darbība reālā Windows vidē vēl nav apstiprināta.

[Kontrolsummas un būvēšana](R11.md) · [Trešo pušu komponenti](THIRD_PARTY.md) · [MIT](../LICENSE) · [Ziņot par problēmu](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/issues/new/choose)
