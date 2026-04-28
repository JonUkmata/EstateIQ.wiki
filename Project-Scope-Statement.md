# Project Scope Statement

## Emri i Projektit

**EstateIQ**

## Përshkrimi i Projektit

EstateIQ është një platformë web për menaxhimin e pronave të paluajtshme. Sistemi synon të ndihmojë agjencitë, agjentët dhe përdoruesit në organizimin, kërkimin, analizimin dhe menaxhimin e informatave rreth pronave.

Platforma përfshin menaxhimin e pronave, kompanive, agjentëve, tipeve dhe statuseve të pronave. Gjithashtu, sistemi planifikon të përfshijë funksionalitete më të avancuara si vizualizimi i pronave në hartë, ruajtja e pronave të preferuara, njoftimet dhe parashikimi i çmimit të pronës përmes Machine Learning.

Qëllimi kryesor i projektit është të krijojë një sistem të centralizuar, të lehtë për përdorim dhe të përshtatshëm për nevojat e tregut të patundshmërive.

## Problemi Që Zgjidh Projekti

Në shumë raste, menaxhimi i pronave bëhet përmes mënyrave jo të centralizuara, si dokumente të shpërndara, komunikim manual ose platforma të kufizuara. Kjo mund të shkaktojë:

- vështirësi në organizimin e pronave;
- mungesë të informatave të sakta dhe të përditësuara;
- vështirësi në lidhjen e pronave me agjentë dhe kompani;
- kërkim joefikas të pronave;
- mungesë të analizës së çmimeve dhe lokacionit;
- proces më të ngadalshëm për përdoruesit dhe agjentët.

EstateIQ synon ta zgjidhë këtë problem duke ofruar një platformë ku të dhënat ruhen në mënyrë të strukturuar dhe mund të menaxhohen përmes një ndërfaqeje moderne web.

## Qëllimi i Projektit

Qëllimi i EstateIQ është të digjitalizojë procesin e menaxhimit të pronave të paluajtshme dhe të ofrojë një sistem që mundëson:

- krijimin dhe menaxhimin e pronave;
- lidhjen e pronave me kompani dhe agjentë;
- kategorizimin e pronave sipas tipit dhe statusit;
- kërkimin dhe filtrimin e pronave;
- paraqitjen e pronave në hartë;
- analizimin e të dhënave të pronës;
- parashikimin e çmimit të pronës përmes Machine Learning;
- përmirësimin e përvojës së përdoruesit gjatë kërkimit të pronave.

## Përdoruesit Kryesorë

Sistemi është i orientuar për disa lloje përdoruesish:

| Përdoruesi | Përshkrimi |
|---|---|
| Përdorues |  Mund të shikojë dhe kërkojë prona të publikuara,të ruajë prona të preferuara dhe të përdorë funksionalitete të personalizuara. |
| Agjent  | Mund të krijojë, përditësojë dhe menaxhojë prona që i janë caktuar. |
| Administrator | Menaxhon kompanitë, agjentët, tipet e pronave, statuset dhe të dhënat kryesore të sistemit. |
| Sistemi ML | Analizon të dhënat e pronës dhe ofron parashikim të çmimit. |

## Project Deliverables

Në kuadër të projektit EstateIQ pritet të dorëzohen këto rezultate:

### 1. Backend API

- API për menaxhimin e pronave.
- API për tipet e pronave.
- API për statuset e pronave.
- API për kompanitë.
- API për agjentët.
- Validime dhe rregulla biznesi.
- Integrim me databazën.
- Endpoint-e për testim të sistemit, databazës dhe Redis.

### 2. Frontend Web Application

- Ndërfaqe web për përdoruesit.
- Faqe për listimin e pronave.
- Formë për krijimin e pronave.
- Dropdowns për kompani, agjentë, tipe dhe statuse.
- Validime në anën e frontend-it.
- Dizajn responsive për përdorim në pajisje të ndryshme.

### 3. Database

- Databazë relacionale për ruajtjen e të dhënave.
- Tabela për prona, kompani, agjentë, tipe dhe statuse.
- Relacione ndërmjet entiteteve.
- Constraints dhe indexes për integritet dhe performancë.
- Seed data për zhvillim dhe testim.

### 4. Map Module

- Ruajtja e koordinatave `Latitude` dhe `Longitude`.
- Paraqitja e pronave në hartë.
- Kërkim dhe eksplorim i pronave sipas lokacionit.

### 5. Machine Learning Module

- Modul për parashikimin e çmimit të pronës.
- Përdorimi i të dhënave të pronës për të gjeneruar vlerësim të përafërt.
- Integrim i rezultatit të ML me aplikacionin.

### 6. Testing And Documentation

- Unit tests dhe integration tests për backend.
- Smoke test checklist.
- Dokumentim teknik.
- Dokumentim Agile/Scrum.
- User stories, use cases, use case diagrams dhe sprint documentation.

## Funksionalitetet Kryesore Në Scope

Funksionalitetet që përfshihen në scope të projektit janë:

- regjistrimi dhe autentikimi i përdoruesve;
- menaxhimi i pronave;
- listimi i pronave;
- krijimi i pronave të reja;
- përditësimi i pronave;
- kërkimi dhe filtrimi i pronave;
- menaxhimi i kompanive;
- menaxhimi i agjentëve;
- lidhja e agjentëve me kompani;
- menaxhimi i tipeve të pronave;
- menaxhimi i statuseve të pronave;
- ruajtja e pronave të preferuara;
- paraqitja e pronave në hartë;
- parashikimi i çmimit të pronës;
- dashboard për statistika dhe informata kryesore;
- testimi dhe validimi i funksionaliteteve kryesore.

## Funksionalitetet Jashtë Scope-it

Për versionin aktual të projektit, këto funksionalitete nuk janë pjesë e scope-it kryesor:

- pagesa online për blerje ose qira të pronave;
- nënshkrimi digjital i kontratave;
- integrim me banka;
- integrim me institucione kadastrale;
- aplikacion mobil native për Android/iOS;
- integrim me platforma të jashtme të shpalljeve;
- verifikim ligjor i dokumenteve të pronës.

Këto mund të konsiderohen si funksionalitete të mundshme për faza të ardhshme.

## Acceptance Criteria Në Nivel Projekti

Projekti konsiderohet i suksesshëm nëse plotësohen këto kritere:

- sistemi mund të ekzekutohet lokalisht sipas udhëzimeve të dokumentuara;
- backend API funksionon dhe ofron endpoint-et kryesore;
- databaza krijohet dhe përditësohet përmes migrations;
- prona mund të krijohet dhe të ruhet në databazë;
- prona mund të listohet në frontend;
- tipi, statusi, kompania dhe agjenti mund të lidhen me pronën;
- koordinatat e pronës ruhen dhe kthehen nga API;
- testet kryesore të backend-it kalojnë me sukses;

## Kufizimet e Projektit

### Kufizime Kohore

Projekti zhvillohet brenda një periudhe të kufizuar akademike. Për këtë arsye, funksionalitetet ndahen në sprint-e dhe prioritet kanë modulet bazë që demonstrojnë vlerën kryesore të sistemit.

### Kufizime Teknike

Projekti është i ndërtuar me teknologji specifike:

- ASP.NET Core për backend;
- React për frontend;
- SQL Server për databazë;
- Redis për caching;
- Machine Learning si modul i ndarë.

Ndryshimi i këtyre teknologjive gjatë projektit mund të shkaktojë vonesa dhe ristrukturim.

### Kufizime Të Ekipit

Ekipi ka kapacitet të kufizuar kohor dhe teknik. Disa teknologji mund të jenë të reja për anëtarët e ekipit, prandaj kërkohet mësim dhe përshtatje gjatë zhvillimit.

### Kufizime Të Infrastrukturës

Sistemi fillimisht zhvillohet dhe testohet në ambient lokal. Performanca, deployment-i në production dhe shkallëzimi real mund të kërkojnë konfigurime shtesë në faza të mëvonshme.

### Kufizime Të Sigurisë

Në fazën fillestare, fokusi është në ndërtimin e funksionaliteteve bazë. Siguria e plotë, autorizimi i avancuar, auditimi dhe mbrojtja production-grade do të trajtohen gradualisht.

## Supozimet

Gjatë planifikimit të projektit bëhen këto supozime:

- përdoruesit kanë qasje në internet;
- agjencitë kanë të dhëna bazë për pronat që duan të menaxhojnë;
- çdo pronë i takon një kompanie dhe mund të lidhet me një agjent;
- të dhënat për çmimin, sipërfaqen dhe lokacionin janë të mjaftueshme për analizë fillestare;
- sistemi do të zhvillohet gradualisht përmes sprint-eve;
- dokumentimi do të përditësohet gjatë zhvillimit të projektit.

## Statusi Aktual I Scope-it

**Status:** Draft / Në zhvillim  
**Mbulimi aktual:** Sprint 1 - Sprint 2  
**Shënim:** Ky scope mund të përditësohet gjatë sprint-eve të ardhshme nëse ndryshojnë kërkesat, prioritetet ose funksionalitetet e projektit.
