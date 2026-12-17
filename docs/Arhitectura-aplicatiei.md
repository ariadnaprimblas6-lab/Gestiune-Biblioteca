# Arhitectura modulară a aplicației -- Gestionarea unei biblioteci

## 1. Introducere

Aplicația desktop „Gestionarea unei biblioteci" este proiectată pe baza
unei arhitecturi modulare. Arhitectura separă responsabilitățile în trei
componente principale: interfața grafică (GUI), logica aplicației și
stratul de date.

Această separare facilitează organizarea aplicației, permite modificarea
unei componente fără afectarea directă a celorlalte și face mai ușoară
extinderea ulterioară a funcționalităților.

## 2. Structura generală

Arhitectura conceptuală a aplicației este alcătuită din următoarele
niveluri:

1.  Interfața grafică (GUI).
2.  Logica aplicației.
3.  Stratul de date.

Fluxul general de comunicare este:

``` text
+----------------------------------+
|       INTERFATA GRAFICA (GUI)    |
| Catalog | Carte noua | Imprumut  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        LOGICA APLICATIEI         |
| Validare | Carti | Imprumuturi   |
+----------------------------------+
                 |
                 v
+----------------------------------+
|           STRATUL DE DATE        |
| Carti | Cititori | Imprumuturi   |
+----------------------------------+
```

## 3. Interfața grafică (GUI)

Interfața grafică reprezintă componenta prin care bibliotecarul
interacționează cu aplicația. Aceasta afișează informațiile și preia
comenzile utilizatorului.

Responsabilități: - Afișarea catalogului de cărți. - Prezentarea
câmpurilor de căutare și filtrare. - Afișarea formularului pentru
adăugarea unei cărți. - Afișarea formularului pentru împrumut și
retur. - Preluarea datelor introduse de utilizator. - Afișarea mesajelor
de confirmare sau a erorilor.

Interfața grafică nu trebuie să conțină regulile principale de
gestionare a cărților și împrumuturilor. Ea transmite solicitările către
logica aplicației.

## 4. Logica aplicației

Logica aplicației reprezintă componenta responsabilă de aplicarea
regulilor de funcționare și de prelucrarea solicitărilor primite de la
interfața grafică.

Responsabilități: - Verificarea corectitudinii datelor introduse. -
Gestionarea operațiilor de adăugare, modificare și ștergere a
cărților. - Realizarea căutării și filtrării. - Verificarea
disponibilității unei cărți înainte de înregistrarea unui împrumut. -
Înregistrarea împrumuturilor și retururilor. - Actualizarea stării de
disponibilitate a cărților.

De exemplu, la solicitarea unui împrumut, logica aplicației verifică
dacă există exemplare disponibile și dacă datele necesare au fost
completate.

## 5. Stratul de date

Stratul de date este responsabil de păstrarea și furnizarea
informațiilor utilizate de aplicație. Într-o implementare viitoare,
acesta poate fi realizat printr-o bază de date.

Principalele categorii de date sunt:

### 5.1. Cărți

Pot fi păstrate următoarele informații: - Identificatorul cărții. -
Titlul. - Autorul. - Editura. - Anul publicării. - Categoria. -
ISBN-ul. - Numărul de exemplare.

### 5.2. Cititori

Pot fi păstrate: - Identificatorul cititorului. - Numele și prenumele. -
Datele de contact. - Alte informații necesare evidenței cititorilor.

### 5.3. Împrumuturi

Pot fi păstrate: - Identificatorul împrumutului. - Identificatorul
cărții. - Identificatorul cititorului. - Data împrumutului. - Data
estimată a returnării. - Data returnării efective. - Starea
împrumutului.

## 6. Comunicarea dintre componente

Componentele comunică într-un flux organizat:

1.  Bibliotecarul efectuează o acțiune în interfața grafică.
2.  Interfața transmite solicitarea către logica aplicației.
3.  Logica verifică datele și aplică regulile necesare.
4.  Dacă este necesar, logica solicită citirea sau actualizarea
    informațiilor din stratul de date.
5.  Stratul de date furnizează rezultatul operației.
6.  Logica transmite rezultatul către interfața grafică.
7.  Interfața afișează informațiile actualizate sau un mesaj
    corespunzător.

## 7. Avantajele arhitecturii modulare

-   Separarea clară a responsabilităților.
-   Organizarea mai bună a codului într-o implementare viitoare.
-   Întreținerea și modificarea mai ușoară a aplicației.
-   Posibilitatea extinderii funcționalităților.
-   Reducerea dependenței directe dintre interfață și stocarea datelor.

## 8. Concluzie

Arhitectura modulară propusă separă interfața grafică, logica aplicației
și stratul de date. Fiecare componentă are responsabilități distincte,
iar comunicarea dintre ele urmează un flux clar. Această organizare
oferă o bază potrivită pentru dezvoltarea ulterioară a aplicației
desktop „Gestionarea unei biblioteci".

**Notă:** Documentul descrie arhitectura conceptuală propusă pentru
proiect. El nu afirmă că aplicația sau baza de date au fost deja
implementate.
