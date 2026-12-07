# Modelarea domeniului — TrustNet

Autor: Petcu Andreea Elena  
Discuție: [Modelarea domeniului — GitHub Discussions #5](https://github.com/Olympians-AMSS/TrustNet/discussions/5)  
Status: Finalizat

<!-- SINTEZA:START -->
## Formularea problemei și modelarea domeniului — TrustNet

Problema abordată este lipsa unei reputații reutilizabile între platforme, care să distingă competențele și caracteristicile actorilor și să se bazeze pe colaborări acceptate de participanți. TrustNet permite consultarea reputației fără a certifica executarea contractelor sau adevărul opiniilor exprimate.

- Actorul are identitate stabilă, independentă de numele public, furnizorul de identitate și, pentru agenții AI, operatorul său. Autentificarea este distinctă de verificarea identității.
- Acordul confirmat reunește cel puțin doi participanți distincți și fixează competențele evaluabile. Confirmarea și anularea necesită unanimitate; datele semnate nu se modifică.
- Evaluarea leagă un evaluator, un evaluat, o dimensiune și un acord justificativ. Pentru aceeași combinație evaluator–evaluat–dimensiune există cel mult un rating curent; istoricul nu contribuie direct la reputație.
- Dreptul de evaluare și relevanța ratingului sunt perioade distincte de 24 de luni, calculate de la confirmarea acordului, respectiv emiterea notei.
- Reputația este derivată din ratingurile curente eligibile: mediană și număr de evaluatori distincți pentru fiecare dimensiune, fără scor general. Datele individuale și acordurile sunt private.
- Modelul conceptual precizează identitatea, relațiile, cardinalitățile și regulile domeniului, fără a prescrie clase de implementare, structuri de stocare sau tehnologii. Ambiguitățile privind restaurarea, suspendarea și unificarea competențelor rămân de clarificat.

<!-- SINTEZA:END -->

## Analiza și contribuția completă

### Idei, reguli și decizii

#### Problema, obiectivele, beneficiarii și limitele

**Problema.** Actorii care colaborează în contexte diferite nu dispun întotdeauna de o reputație transferabilă între platforme, iar un scor global nu distinge competențele sau calitățile relevante unei colaborări viitoare.

**Obiectivul.** Un actor poate primi și, dacă este eligibil, emite evaluări asociate acordurilor confirmate, iar orice persoană interesată poate consulta reputația multidimensională rezultată. Reputația rămâne asociată actorului, nu platformei prin care a colaborat. Sistemul nu garantează că o colaborare viitoare va avea succes.

**Beneficiarii.** Persoanele, echipele și organizațiile pot construi sau consulta reputații; agenții AI pot avea reputație distinctă de a operatorului; platformele partenere pot integra reputația și transmiterea acordurilor. Vizitatorii neautentificați pot consulta informațiile publice. Furnizorii de identitate și administratorii au roluri de susținere și control, nu sunt surse implicite de evaluări.

| În scop | În afara scopului |
|---|---|
| Identitatea actorilor și evidența verificării externe | Verificarea directă a identității reale de către TrustNet |
| Evidența acordurilor și acceptării participanților | Negocierea, executarea și arbitrarea contractelor |
| Evaluări, istoric limitat și reputație | Certificarea calității prestației sau a adevărului opiniilor |
| Catalog de competențe, delegare și moderarea fraudei | Plăți, arhivarea contractelor integrale |

Modelul detaliază conceptele centrale și relațiile necesare regulilor de evaluare. Autentificarea, notificările, recuperarea accesului, concurența și administrarea tehnică a cheilor rămân în scopul aplicației, dar mecanismele lor nu sunt proiectate în această contribuție.

#### Formularea și clasificarea cerințelor

Se păstrează numerotarea RF/RNF din [specificații](specificatii.md); tabelul grupează cerințele existente după rolul lor în analiză, fără a introduce funcționalități noi. Unele cerințe pot aparține mai multor categorii.

| Tip | Cerință relevantă | Sursă |
|---|---|---|
| Funcțională | Înregistrarea actorilor și afișarea statutului verificării | RF-01–RF-08 |
| Funcțională | Propunerea, confirmarea și anularea acordurilor | RF-09–RF-15 |
| Funcțională | Emiterea, actualizarea, retragerea și restaurarea evaluărilor | RF-16–RF-21 |
| Funcțională | Administrarea catalogului, consultarea și căutarea reputației | RF-22–RF-26 |
| Funcțională | Delegarea, notificarea, recuperarea accesului și tratarea fraudei | RF-27–RF-33 |
| Regulă a domeniului | Confirmare și anulare unanimă; fără autoevaluare; numai actorii verificați non-AI pot evalua | RF-03, RF-09–RF-13 |
| Regulă a domeniului | Note întregi 1–10, unicitatea ratingului curent și cele două perioade de 24 de luni | RF-13, RF-17–RF-19 |
| Regulă a domeniului | Mediană și număr de evaluatori, fără prag minim sau scor general | RF-23 |
| Restricție | Verificarea identității este exclusiv externă; contractul integral nu este stocat | RF-02, RF-10 |
| Restricție | Semnături criptografice distincte, autorizate explicit | RF-10–RF-11 |
| Calitate | Confidențialitate, securitate, integritate, persistență, consistență și protecția datelor | RNF-01–RNF-06 |

**Verificabilitatea cerințelor.** Confidențialitatea poate fi verificată prin încercări de acces neautorizat; consistența prin compararea reputației cu notele eligibile și prin retrimiterea unei cereri deja confirmate. RF-18 cere actualizare imediată, dar nu fixează o latență măsurabilă. Limitele de trafic, condițiile de încărcare și obiectivele de recuperare nu au valori convenite în specificații; acestea nu sunt inventate aici.

**Statutul afirmațiilor.** Regulile RF/RNF sunt baza documentară a modelului (specificația este marcată Finalizat). Aceasta nu dovedește separat aprobarea fiecărei decizii în echipă; mediana este încă menționată ca alegere de validat în justificările specificației. Consecințele deduse sunt marcate explicit, iar reprezentările conceptuale propuse și întrebările deschise nu sunt tratate ca reguli deja aprobate.

#### Vocabularul domeniului și identitatea conceptelor

| Concept | Semnificație și identitate | Proprietăți relevante |
|---|---|---|
| Actor | Participant identificabil, cu reputație proprie; identificator TrustNet stabil | Tip, nume public opțional |
| Cont | Accesul unui actor la TrustNet; distinct conceptual de identitatea reală | Stare de activare/suspendare |
| Furnizor de identitate | Partener extern acceptat care confirmă identitatea | Statutul acceptării |
| Verificare a identității | Atestarea asociată actorului și furnizorului; reverificarea nu creează un actor nou | Valabilitate, statut |
| Operator | Rol al unui actor verificat care administrează un agent AI | Asocierea curentă cu agentul |
| Propunere de acord | Datele supuse acceptării participanților; nu justifică încă evaluări | Participanți, competențe propuse, amprentă |
| Acord | Colaborare confirmată distinctă de alte colaborări, chiar între aceiași participanți | Data confirmării, amprenta, stare |
| Participare | Asocierea unui actor cu un acord; actorul apare o singură dată în lista participanților | Dovezi de confirmare/anulare |
| Dimensiune evaluabilă | Caracteristică generală sau competență pentru care se exprimă o notă | Denumire, categorie |
| Competență | Dimensiune din catalog, utilizabilă după aprobare | Statutul aprobării, eventuală echivalență |
| Propunere de competență | Solicitarea unui actor de introducere a unei competențe | Competența propusă, rezultat al aprobării |
| Versiune de rating | O notă emisă la un anumit moment, cu acord justificativ; două note egale pot fi versiuni distincte | Valoare, data emiterii, statutul validității |
| Rating curent | Versiunea selectată pentru combinația evaluator–evaluat–dimensiune; poate fi temporar neeligibilă | Rol de versiune curentă, nu o a doua notă |
| Operațiune de istoric | Eveniment distinct de crearea, modificarea, retragerea sau restaurarea unei evaluări | Tip, dată, dovadă de autorizare |
| Reputație pe dimensiune | Rezultat derivat pentru un actor și o dimensiune | Mediană, număr de evaluatori |
| Platformă parteneră | Entitate externă identificată separat, capabilă să transmită solicitări delegate | Identitate proprie |
| Delegare | Permisiune explicită acordată unei platforme de un actor | Permisiuni, statutul revocării |
| Raportare de fraudă | Sesizare a unei suspiciuni, nu dovadă de fraudă în sine | Obiectul suspiciunii |
| Măsură administrativă | Intervenție autorizată asupra ratingurilor, motivată prin dovezi | Tip, motiv, statut |
| Contestație | Cerere de reexaminare a unei măsuri | Rezultatul reexaminării |

Separarea propunerii de acord, a versiunii de rating și a operațiunii de istoric este o **propunere de reprezentare conceptuală**. Nu presupune tabele sau clase distincte în implementare. Identificatorii tehnici pentru conceptele fără cod specificat nu sunt prescriși.

#### Relații și cardinalități

| Relație | Pentru fiecare element din stânga | Pentru fiecare element din dreapta | Sursă |
|---|---|---|---|
| Actor — Acord (prin Participare) | 0..* acorduri | 2..* actori distincți | RF-09, RF-13 |
| Actor — Participare | 0..* participări | Exact 1 actor | RF-09 |
| Acord — Participare | 2..* participări | Exact 1 acord | RF-09–RF-10 |
| Acord — Competență | 0..* competențe | 0..* acorduri | RF-14, RF-16; limita inferioară 0 este dedusă |
| Actor — Furnizor activ | 0..1 furnizor activ | 0..* actori | RF-02–RF-04 |
| Operator — Agent AI | 0..* agenți | 1 operator desemnat | RF-07; limita operatorului este neprecizată |
| Actor — Versiune de rating (emite) | 0..* versiuni | Exact 1 evaluator | RF-17–RF-19 |
| Actor — Versiune de rating (primește) | 0..* versiuni | Exact 1 evaluat | RF-17–RF-19 |
| Acord — Versiune de rating | 0..* versiuni | Exact 1 acord justificativ | RF-18, RF-21 |
| Dimensiune — Versiune de rating | 0..* versiuni | Exact 1 dimensiune | RF-16–RF-17 |
| Actor — Delegare | 0..* delegări | Exact 1 actor | RF-27 |
| Platformă — Delegare | 0..* delegări | Exact 1 platformă | RF-27 |

Cardinalitățile permit actori fără acorduri și acorduri fără ratinguri. Un acord cu zero competențe specifice este o consecință propusă a faptului că dimensiunile generale pot fi evaluate în orice acord; specificația nu fixează explicit minimul listei. Nu se impune o limită asupra numărului agenților administrați de un operator, întrucât RF-07 nu stabilește una. Asocierea cu operatorul desemnat nu înseamnă că verificarea sa rămâne permanent valabilă.

#### Diagrama conceptuală a domeniului

Diagrama reprezintă nucleul acorduri–evaluări–reputație. Atributele sunt valori ale domeniului, iar relațiile nu sunt chei străine. Reputația este reprezentată ca rezultat derivat, nu ca o notă independentă. Relațiile auxiliare sunt documentate separat pentru lizibilitate.

```mermaid
classDiagram
    direction LR
    class Actor {
        identificator TrustNet
        tip
        nume public optional
    }
    class Acord {
        data confirmarii
        amprenta
        stare
    }
    class Participare
    class Dimensiune {
        denumire
        categorie
    }
    class Competenta {
        statut aprobare
    }
    class VersiuneRating {
        valoare
        data emiterii
        statut validitate
    }
    class ReputatieDimensiune {
        mediana derivata
        numar evaluatori derivat
    }
    Actor "1" -- "0..*" Participare : participa
    Acord "1" -- "2..*" Participare : reuneste
    Acord "0..*" -- "0..*" Competenta : fixeaza
    Dimensiune <|-- Competenta
    Actor "1" -- "0..*" VersiuneRating : emite
    Actor "1" -- "0..*" VersiuneRating : primeste
    Acord "1" -- "0..*" VersiuneRating : justifica
    Dimensiune "1" -- "0..*" VersiuneRating : este evaluata
    Actor "1" -- "0..*" ReputatieDimensiune : are
    Dimensiune "1" -- "0..*" ReputatieDimensiune : priveste
```

Generalizarea Competență–Dimensiune exprimă faptul că o competență este un tip de dimensiune; caracteristicile generale sunt cele patru dimensiuni fixe din RF-16. Pentru o pereche actor–dimensiune există cel mult un rezultat agregat la un moment dat. Ratingul curent este un rol al unei versiuni, stabilit prin regulile de mai jos, nu o clasă suplimentară obligatorie.

**Relații auxiliare.** Un cont reprezintă accesul la identitatea actorului; corespondența exactă între conturi suspendate și actorul canonic rămâne de clarificat (RF-05). O verificare privește un actor și un furnizor. Fiecare versiune de rating este asociată verificării în baza căreia a fost emisă (o verificare poate justifica eligibilitatea la emitere pentru zero sau mai multe versiuni), astfel încât să poată fi identificate ratingurile emise sub o verificare frauduloasă (RF-04). Nu se prescrie păstrarea tuturor atestărilor istorice, ci posibilitatea stabilirii acestei legături. Fiecare operațiune de istoric trebuie să permită identificarea versiunii sau versiunilor de rating afectate (RF-19–RF-21); cardinalitățile exacte depind de reprezentarea conceptuală a modificării și restaurării. Propunerea de acord include participanții și competențele propuse; confirmările sunt asociate participanților și acelorași date. O propunere de competență provine de la un actor; unificarea păstrează referințele semnate. O raportare provine de la un utilizator autentificat; o măsură este dispusă de un administrator autorizat; o contestație privește măsura contestată. Specificațiile nu fixează toate cardinalitățile acestor procese (de exemplu, numărul de contestații admise), astfel încât acestea nu sunt impuse prin diagramă.

#### Reguli ale domeniului

- **RD-01 — Identitate.** Identificatorul TrustNet distinge actorii. Aceeași identitate reală verificată trebuie asociată unui singur actor, indiferent de furnizorul de identitate. Numele public, verificarea și operatorul agentului AI nu definesc identitatea actorului. Modificarea datelor de identificare păstrează contul și reputația dacă furnizorul confirmă continuitatea identității. Conturile duplicate sunt suspendate; actorul păstrează un singur cont, iar evaluările emise și primite prin conturile eliminate sunt șterse, fără transfer. (RF-01–RF-08)
- **RD-02 — Confirmare.** Un acord confirmat are cel puțin doi participanți distincți, fiecare cu acceptare autentică asupra acelorași date. O acceptare parțială nu conferă drept de evaluare. (RF-09–RF-11)
- **RD-03 — Imuabilitate.** După confirmare, participanții și competențele semnate nu se modifică. Anularea necesită acceptare unanimă; schimbarea stării nu rescrie datele semnate. (RF-12, RF-14)
- **RD-04 — Eligibilitatea evaluatorului.** Emiterea este permisă numai unui actor verificat, non-AI, care nu are dreptul suspendat și poate efectua operațiuni noi. Agentul AI poate primi evaluări, nu poate emite. (RF-03–RF-07, RF-30)
- **RD-05 — Apartenență.** Evaluatorul și evaluatul sunt participanți distincți ai acordului justificativ. Nu este necesară o interacțiune directă între ei. (RF-13)
- **RD-06 — Dimensiuni.** Respectarea angajamentelor, promptitudinea, comunicarea și flexibilitatea sunt caracteristici generale. Competențele specifice trebuie să fie aprobate înainte de semnare și prevăzute în acord; evaluarea oricărei dimensiuni este opțională. (RF-14, RF-16)
- **RD-07 — Drept temporal.** Dreptul de evaluare durează 24 de luni de la confirmarea acordului și încetează prin anularea lui. Modificarea și retragerea cer un drept valabil. (RF-12–RF-13, RF-18)
- **RD-08 — Valoare și unicitate.** Nota este întreagă, între 1 și 10 inclusiv. Pentru tripletul ordonat evaluator–evaluat–dimensiune există cel mult un rating curent, indiferent de acord. (RF-17)
- **RD-09 — Relevanță.** Nota este relevantă 24 de luni de la emitere. Expirarea dreptului de evaluare nu implică expirarea notei. (RF-13, RF-18)
- **RD-10 — Istoric.** Operațiunile de creare, modificare, retragere și restaurare a evaluărilor se păstrează privat timp de 24 de luni, împreună cu evaluatorul, evaluatul, dimensiunea, valoarea, data, tipul operațiunii și dovada autorizării. Evaluatorul poate consulta istoricul fără a-l modifica, iar administratorii autorizați îl pot consulta în scopuri de securitate. După recuperarea accesului, restaurarea unei versiuni produce o nouă operațiune de audit, păstrează data emiterii originale și nu prelungește relevanța notei. Notele expirate sau invalidate definitiv nu pot fi restaurate. (RF-19–RF-20, RNF-03)
- **RD-11 — Anulare și restaurare.** Anularea invalidează notele justificate de acordul respectiv; dacă ratingul curent este afectat, se reactivează cea mai recentă versiune anterioară încă validă, susținută de alt acord neanulat, dacă există. În absența unei versiuni anterioare eligibile, ratingul curent dispare. (RF-12, RF-21)
- **RD-12 — Eligibilitate statistică.** Pierderea verificării evaluatorului exclude temporar ratingurile emise, fără ștergere. Reverificarea poate reactiva notele încă valabile. Frauda de identitate confirmată le invalidează definitiv pe cele emise sub verificarea frauduloasă. Dezactivarea contului nu elimină automat notele emise altora. (RF-04, RF-06)
- **RD-13 — Catalog și unificare.** Catalogul competențelor este centralizat și fără ierarhie. Actorii pot propune competențe noi, utilizabile numai după aprobare. Competențele echivalente pot fi unificate fără a modifica acordurile semnate. Pentru același evaluator și evaluat se păstrează ratingul cel mai recent în dimensiunea rezultată. (RF-22, RF-17)
- **RD-14 — Agregare.** Numai ratingurile curente eligibile contribuie, cu pondere egală. Reputația publică este mediana și numărul evaluatorilor distincți; fără note eligibile, dimensiunea este neevaluată. (RF-23)
- **RD-15 — Vizibilitate.** Acordurile și ratingurile individuale sunt private; reputația actorilor activi este publică. Evaluatul nu vede notele individuale sau evaluatorii. Identificatorul TrustNet, tipul actorului și statutul verificării sunt publice, iar publicarea numelui sau a denumirii este opțională. Datele private de verificare nu sunt publice. Actorul nu poate ascunde selectiv competențele cu ratinguri valide. Reputația și căutarea sunt disponibile inclusiv utilizatorilor neautentificați. Căutarea include actorii activi, după identificator, nume public sau competențe, cu filtrare după mediană și număr de evaluatori, fără clasament general. Confidențialitatea evaluărilor individuale nu garantează imposibilitatea deducerii unor note din statisticile cu puțini evaluatori. (RF-06, RF-08, RF-24–RF-26, RNF-06)
- **RD-16 — Delegare.** Revocarea permisiunii oprește operațiunile delegate viitoare, nu efectele celor deja confirmate. Platforma nu poate semna autonom în numele actorului. (RF-11, RF-27)
- **RD-17 — Administrare.** Suspendarea preventivă este distinctă de invalidarea definitivă. Invalidarea definitivă necesită dovezi de fraudă sau de încălcare a regulilor TrustNet, nu o apreciere diferită asupra calității prestației. Actorii afectați pot solicita reexaminarea unei măsuri administrative. Contestația nu suspendă măsura. Revocarea deciziei restabilește ratingurile neexpirate cu data inițială, fără a anula alte cauze independente de invalidare (consecință dedusă din regulile de validitate). Accesul administrativ la istoricul privat și deciziile administrative sunt înregistrate. (RF-32–RF-33)
- **RD-18 — Administrarea agenților AI.** Fiecare agent AI este administrat de un operator verificat, care autorizează acordurile în numele agentului. Identificatorul public al operatorului este afișat în profilul agentului. Schimbarea operatorului nu modifică identitatea, acordurile sau reputația agentului. (RF-07)
- **RD-19 — Retenția acordurilor.** Se păstrează numai informațiile minimale necesare pentru acordurile care justifică ratinguri active sau încă restaurabile. Dovezile care nu mai justifică evaluări sunt eliminate; nu se păstrează un istoric contractual permanent. Retenția acordurilor încă evaluabile, dar fără ratinguri, rămâne de clarificat. (RF-13, RF-15)
- **RD-20 — Operațiuni concurente.** În cazul modificărilor concurente ale aceluiași rating, modificarea directă în TrustNet prevalează asupra celei delegate. Pentru operațiuni de aceeași prioritate prevalează ultima procesată. Retrimiterea aceleiași solicitări nu produce operațiuni duplicate. (RF-28)
- **RD-21 — Compromiterea accesului.** Compromiterea cheii de acord suspendă acordul afectat până la reconfirmare. Compromiterea secretului principal suspendă temporar dreptul de evaluare până la recuperarea securizată a accesului, fără invalidarea automată a acordurilor și ratingurilor anterioare. Efectul suspendării acordului asupra statisticilor rămâne de clarificat. (RF-30)
- **RD-22 — Recuperarea accesului.** Recuperarea contului inaccesibil se face prin reverificarea identității la un furnizor acceptat și resetarea credențialelor. Pierderea accesului la cont nu anulează în sine ratingurile emise anterior. (RF-31)

#### Reputația ca rezultat derivat

Pentru actorul A, dimensiunea D și momentul t, se consideră colecția ratingurilor curente eligibile pentru perechea (A, D), păstrând valorile identice provenite de la evaluatori distincți. Fiecare evaluator contribuie cel mult cu o notă. Sunt excluse notele expirate, retrase, invalidate, suspendate administrativ sau excluse prin RF-04, precum și cele care nu mai sunt justificate de acordul relevant, potrivit regulilor aplicabile.

Dacă notele ordonate sunt v1, ..., vn, pentru n impar mediana este nota centrală, iar pentru n par este media celor două note centrale. Dacă n = 0, rezultatul este „Neevaluat”, nu 0. Numărul evaluatorilor este n. O notă individuală este întreagă, dar mediana poate fi fracționară.

Nu se deduce o politică de excludere statistică automată pentru compromiterea secretului principal: RF-30 suspendă dreptul de evaluare, fără invalidare automată a notelor anterioare. Efectul suspendării acordului asupra statisticilor necesită clarificare separată.

### Justificări și alternative

- **Identitate stabilă vs. identificare prin nume:** două persoane pot avea același nume, iar numele se poate schimba. Identificatorul TrustNet păstrează continuitatea reputației fără a transforma numele public într-o cheie de identificare.
- **Acord distinct vs. relație permanentă între doi actori:** o relație simplă nu distinge colaborările repetate, datele confirmării sau competențele semnate; ar face imposibilă restaurarea corectă după anularea unui anumit acord. Participarea permite și acordurile multilaterale.
- **Rating unic fără istoric vs. versiuni:** suprascrierea singurei note pierde informația necesară RF-20 și RF-21. Păstrarea tuturor notelor ca evaluări active încalcă RF-17. Modelul separă versiunea curentă de versiunile istorice și de operațiunile efectuate asupra lor.
- **Dreptul de evaluare ca entitate vs. regulă derivată:** dreptul poate fi dedus din acord, participare, moment, dimensiune și eligibilitatea evaluatorului. Nu este necesară o identitate independentă a dreptului în modelul conceptual; reprezentarea sa în implementare rămâne deschisă.
- **Reputație independentă vs. rezultat derivat:** reputația nu este editabilă separat de evaluări. Alegerea între calcul la cerere și păstrarea unor rezultate precalculate aparține proiectării, cu respectarea consistenței.
- **Unificarea competențelor prin rescriere vs. echivalență conceptuală:** rescrierea listei din acord contrazice RF-12 și RF-22. Se propune păstrarea competențelor semnate și interpretarea echivalenței la evaluare/agregare; regulile temporale ale unificării trebuie clarificate.

### Scenarii, verificări și limite

Scenariile sunt verificări conceptuale, nu rezultate ale unor teste executate pe o aplicație. Fiecare pornește independent de la starea inițială indicată.

| Stare inițială | Acțiune | Rezultat așteptat / ce rămâne neschimbat | Reguli |
|---|---|---|---|
| A1 și A2 au același nume public | A1 își schimbă numele | Actorii rămân distincți; acordurile și reputația lui A1 se păstrează | RD-01 |
| A1 nu are acorduri | Își creează profilul activ | Modelul permite zero participări și reputație neevaluată | RF-01, RF-23, RF-25 |
| Propunere cu A1, A2, A3; doar A1 și A2 au confirmat | A1 încearcă să evalueze A2 | Respins; nu există acord confirmat care să autorizeze nota | RD-02 |
| Acord confirmat între A1, A2, A3 | A1 verificat evaluează A3, fără interacțiune directă | Permis dacă dimensiunea și perioada sunt eligibile | RD-04–RD-07 |
| Acord între A1 și A2; A3 nu participă | A1 încearcă să evalueze A3 prin acel acord | Respins; nicio notă nouă | RD-05 |
| A1 participă la un acord | A1 se evaluează pe sine | Respins; reputația nu se schimbă | RD-05 |
| A2 este neverificat | A2 confirmă un acord și încearcă apoi să emită o notă | Confirmarea este permisă; evaluarea este respinsă | RF-03, RD-04 |
| Agentul AI G are operatorul O1 și note primite | Operatorul devine O2 verificat | Identitatea, acordurile și notele lui G rămân aceleași | RD-01 |
| Acordul X conține doar competența C1 | A1 încearcă să evalueze competența C2 neechivalentă | Respins; C2 nu este prevăzută în X | RD-06 |
| A1 și A2 au două acorduri valabile; ratingul A1→A2 pentru C1 este 6 | A1 emite 9 prin al doilea acord | Numai 9 este curent; versiunea 6 rămâne istorică în perioada de retenție | RD-08, RD-10 |
| Ratingul curent 9 este susținut de X2; versiunea 6 este încă validă, susținută de X1 | X2 este anulat unanim | Ratingul 6 devine curent cu data originală; numărul evaluatorilor nu crește | RD-11 |
| Acord confirmat la 01.01.2027; rating emis la 01.12.2028 | Consultare la 01.06.2029 | Dreptul de evaluare a expirat, dar ratingul încă este relevant, dacă nu există alte excluderi | RD-07, RD-09 |
| Un evaluator verificat are o notă curentă relevantă | Verificarea îi expiră | Nota este exclusă, nu ștearsă; poate reveni după reverificare dacă este încă valabilă | RD-12 |
| Note eligibile: 1, 7, 8, 10 de la evaluatori distincți | Consultarea reputației | Mediană 7,5; patru evaluatori | RD-14 |
| O singură notă eligibilă, 3 | Consultarea reputației | Mediană 3; un evaluator; fără prag minim | RD-14 |
| Actor fără note eligibile pentru C1 | Consultarea reputației | „Neevaluat”, nu nota 0 | RD-14 |
| A1 are o notă emisă de A2 | A1 solicită identitatea evaluatorului și nota individuală | Acces respins; rezultatul agregat rămâne public dacă profilul este activ | RD-15 |
| Platforma P are o delegare revocată după confirmarea acordului X | P încearcă o nouă operațiune delegată | Respins; X rămâne confirmat | RD-16 |
| O solicitare de actualizare deja confirmată este retransmisă | Sistemul procesează retransmiterea | Nu apare o a doua operațiune efectivă | RF-28 |
| Agentul AI G are identitate verificată și participă la un acord valabil | G încearcă să emită un rating | Respins, indiferent de statutul verificării | RD-04 |
| A1 a emis un rating valid pentru A2 | Contul lui A1 este dezactivat | Ratingul acordat lui A2 nu dispare automat | RD-12 |
| Ratingul curent este justificat de X; nu există versiuni anterioare eligibile | X este anulat unanim | Ratingul curent dispare | RD-11 |
| Note eligibile: 2, 8, 8 de la trei evaluatori distincți | Consultarea reputației | Mediană 8; trei evaluatori | RD-14 |
| A1 are ratinguri valide pentru o competență | A1 încearcă să ascundă selectiv competența | Respins; reputația pe competență nu poate fi ascunsă selectiv | RD-15 |
| A1 a evaluat A2 în două competențe echivalente, C1 și C2 | C1 și C2 sunt unificate | Se păstrează ratingul cel mai recent pentru tripletul rezultat; acordurile semnate nu sunt rescrise | RD-13 |
| O modificare directă și una delegată vizează concurent același rating | Sistemul rezolvă conflictul | Prevalează modificarea directă | RD-20 |
| Un participant nu mai are acces la cont, iar ceilalți doresc anularea acordului | Ceilalți confirmă anularea fără participantul inaccesibil | Acordul nu este anulat în lipsa unanimității | RD-03 |

#### Exemplu de stare concretă a modelului

A1, A2 și A3 sunt actori verificați non-AI; X1 și X2 sunt acorduri confirmate, neanulate, cu participanții și competențele indicate. Toate notele din exemplu sunt în perioada de relevanță, fără alte excluderi.

| Acord | Participanți | Competențe |
|---|---|---|
| X1 | A1, A2, A3 | Programare |
| X2 | A1, A2 | Programare |

| Versiune | Evaluator | Evaluat | Dimensiune | Acord justificativ | Notă | Rol |
|---|---|---|---|---|---|---|
| V1 | A1 | A2 | Programare | X1 | 6 | Istorică |
| V2 (mai recentă decât V1) | A1 | A2 | Programare | X2 | 9 | Curentă |
| V3 | A3 | A2 | Programare | X1 | 7 | Curentă |

În această stare, reputația lui A2 pentru Programare este mediana 8, cu doi evaluatori. După anularea unanimă a X2, V2 este invalidată, V1 este reactivată, iar reputația devine 6,5, tot cu doi evaluatori. V3 și X1 rămân neschimbate. V1 și V2 nu sunt simultan curente.

#### Verificarea modelului și efectul unei schimbări

Modelul permite acorduri multilaterale, actori fără colaborări, ratinguri repetate cu istoric și evaluări diferite pentru direcțiile A1→A2 și A2→A1. Cardinalitățile singure nu exclud autoevaluarea, ratingurile bazate pe acorduri străine sau mai multe note curente pentru același triplet; RD-05 și RD-08 completează diagrama.

**Schimbare ipotetică, nu cerință:** dacă echipa ar permite câte un rating curent per acord, unicitatea din RD-08 ar trebui extinsă la acordul justificativ. RD-14 ar necesita o nouă regulă pentru a împiedica multiplicarea influenței aceluiași evaluator, iar RD-11 ar trebui revizuită. Cardinalitățile structurale ale diagramei nu ar fi suficiente pentru a exprima schimbarea. Alternativa nu este adoptată în modelul actual.

### Întrebări rămase deschise

| Întrebare | Impact asupra modelului |
|---|---|
| Ce se semnează pentru un acord creat fără document contractual extern? (RF-10) | Clarifică datele imuabile și semnificația amprentei. |
| Cum se recunoaște aceeași identitate între furnizori independenți? (RF-01, RF-05) | Clarifică unicitatea actorului și relația actor–cont duplicat. |
| Un acord poate avea explicit zero competențe specifice? (RF-14, RF-16) | Confirmă sau schimbă limita inferioară a relației Acord–Competență. |
| Ce se întâmplă cu ratingurile unui acord suspendat pentru compromiterea cheii? (RF-30) | Decide dacă acestea sunt excluse temporar din reputație; suspendarea nu trebuie confundată cu anularea. |
| Restaurarea manuală cere un drept de evaluare încă valabil? Ce se întâmplă dacă versiunea a fost retrasă voluntar? (RF-18–RF-21) | Clarifică eligibilitatea versiunilor restaurabile și diferența dintre retragere și invalidare. |
| După unificarea competențelor, acordurile vechi permit emiterea de note în dimensiunea rezultată? Cum se tratează egalitățile de dată? (RF-14, RF-22) | Clarifică interpretarea dimensiunilor semnate și selecția ratingului curent. |
| Ce dovezi minimale se păstrează pentru acordurile încă evaluabile, dar fără ratinguri? (RF-13, RF-15) | Previne eliminarea prematură a dovezii necesare unui drept de evaluare activ. |
| Ce se întâmplă cu agentul AI dacă operatorul își pierde verificarea? (RF-07) | Clarifică validitatea administrării și autorizarea acordurilor noi. |
| Cum se tratează exact limita de 24 de luni și datele la sfârșit de lună? (RF-13, RF-18–RF-19) | Fixează criteriul temporal verificabil, fără a confunda dreptul, relevanța și retenția. |
| Ce praguri de latență, trafic și recuperare sunt acceptabile? (RF-18, RF-26, RNF-04–RNF-05) | Permite criterii măsurabile de calitate; nu schimbă modelul conceptual central. |

## Referințe

- [Specificații TrustNet](specificatii.md) — RF-01–RF-33, RNF-01–RNF-06.
- [GitHub Discussions #5 — Modelarea domeniului](https://github.com/Olympians-AMSS/TrustNet/discussions/5).
- [TrustNet.html — prezentarea inițială](https://olympians-amss.github.io/TrustNet/TrustNet.html) — consultată pentru context; în caz de diferențe se urmează specificația scrisă.
- [AMSS — Cursul 3: Formularea problemei și a cerințelor](https://traiansf.github.io/class/amss2026/curs/03-cerinte.html).
- [AMSS — Cursul 4: Modelarea domeniului](https://traiansf.github.io/class/amss2026/curs/04-domeniu.html).
- [AMSS — Laboratorul 2: Cerințe și modelarea domeniului](https://traiansf.github.io/class/amss2026/lab/02-modelare.html).
