# Documentația proiectului -- Gestionarea unei biblioteci

## 1. Introducere

Proiectul „Gestionarea unei biblioteci" constă în proiectarea unui
prototip de aplicație desktop destinat evidenței fondului de carte și
gestionării împrumuturilor și retururilor. Aplicația este concepută
pentru a sprijini activitatea bibliotecarului prin organizarea
informațiilor despre cărți și cititori și prin facilitarea operațiilor
uzuale dintr-o bibliotecă.

În cadrul acestui proiect sunt realizate proiectarea interfeței grafice
în Figma, modelarea funcționalităților printr-o diagramă UML de cazuri
de utilizare și descrierea arhitecturii modulare.

## 2. Scopul proiectului

Scopul proiectului este elaborarea unui prototip interactiv, ușor de
utilizat, care ilustrează modul în care pot fi administrate cărțile și
operațiile de împrumut și retur într-o bibliotecă.

Prototipul reprezintă modelul vizual și funcțional al aplicației. El nu
presupune, în această etapă, implementarea unei baze de date sau a unui
sistem software complet.

## 3. Obiectivele proiectului

-   Proiectarea unei interfețe grafice clare și intuitive pentru o
    aplicație desktop.
-   Organizarea catalogului de cărți într-o formă ușor de consultat.
-   Prezentarea unor funcții de căutare și filtrare a cărților.
-   Proiectarea unui formular pentru înregistrarea unei cărți noi.
-   Proiectarea unui ecran pentru înregistrarea împrumuturilor și
    retururilor.
-   Modelarea scenariilor principale printr-o diagramă UML de cazuri de
    utilizare.
-   Descrierea separării dintre interfața grafică, logica aplicației și
    stratul de date.
-   Utilizarea Git și GitHub pentru versionarea și organizarea
    fișierelor proiectului.

## 4. Utilizatorii aplicației

Utilizatorul principal al aplicației este bibliotecarul. Acesta consultă
catalogul, caută cărți, înregistrează cărți noi și gestionează
împrumuturile și retururile.

Cititorul este persoana despre care se păstrează informații în evidența
bibliotecii și căreia i se poate atribui un împrumut.

## 5. Funcționalitățile principale

### 5.1. Gestionarea catalogului

-   Afișarea listei de cărți.
-   Căutarea unei cărți după titlu sau autor.
-   Filtrarea cărților după categorie sau disponibilitate.
-   Consultarea informațiilor despre fiecare carte.

### 5.2. Înregistrarea unei cărți noi

Formularul de adăugare permite introducerea informațiilor necesare
despre o carte, precum:

-   Titlul cărții.
-   Autorul.
-   Editura.
-   Anul publicării.
-   Categoria.
-   ISBN-ul.
-   Numărul de exemplare.

### 5.3. Gestionarea împrumuturilor și retururilor

Interfața pentru împrumut și retur permite selectarea cititorului și a
cărții, completarea datelor aferente operației și indicarea stării
împrumutului.

Informațiile urmărite pot include:

-   Numele cititorului.
-   Titlul cărții.
-   Data împrumutului.
-   Data estimată a returnării.
-   Data returnării efective.
-   Starea operației.

## 6. Descrierea ecranelor prototipului

Prototipul interactiv este proiectat în Figma și cuprinde cel puțin trei
ecrane principale.

### 6.1. Catalogul principal al cărților

Ecranul principal prezintă catalogul bibliotecii. Acesta include o zonă
de căutare, opțiuni de filtrare, lista cărților și butoane pentru
accesarea operațiilor de adăugare și împrumut/retur.

### 6.2. Fereastra pentru înregistrarea unei cărți noi

Fereastra modală conține câmpurile necesare introducerii datelor unei
cărți. Utilizatorul poate completa formularul, poate salva informațiile
sau poate anula operația.

### 6.3. Fereastra pentru înregistrarea unui împrumut/retur

Acest ecran permite selectarea cititorului și a cărții, completarea
datelor operației și alegerea acțiunii corespunzătoare: înregistrarea
unui împrumut sau confirmarea unui retur.

### 6.4. Navigarea între ecrane

Ecranele sunt conectate în fila Prototype din Figma. Butoanele și
elementele interactive permit trecerea de la catalog la formularele de
înregistrare și revenirea la ecranul principal.

## 7. Instrumente utilizate

-   **Figma** -- proiectarea interfeței grafice și realizarea
    prototipului interactiv.
-   **Draw.io (diagrams.net)** -- elaborarea diagramei UML.
-   **Git** -- gestionarea versiunilor proiectului.
-   **GitHub** -- găzduirea repository-ului și colaborarea prin ramuri
    și Pull Request.

## 8. Rezultatele proiectului

În urma activităților sunt obținute: - Un prototip Figma cu minimum trei
ecrane conectate interactiv. - O diagramă UML de cazuri de utilizare. -
Documentația proiectului. - Descrierea arhitecturii modulare. - Un
repository GitHub organizat în directoarele `docs/`, `diagrams/` și
`prototype/`.

## 9. Concluzie

Proiectul prezintă etapele de proiectare a unei aplicații desktop pentru
gestionarea unei biblioteci. Prin realizarea prototipului, a diagramei
UML și a documentației tehnice sunt evidențiate funcționalitățile
principale, interacțiunea utilizatorului cu aplicația și separarea
componentelor acesteia. Utilizarea Git și GitHub permite păstrarea
structurată a fișierelor și urmărirea modificărilor realizate.
