# 📚 Gestionarea unei biblioteci

## 1. Descrierea proiectului

Proiectul „Gestionarea unei biblioteci” presupune proiectarea unei aplicații desktop destinate gestionării fondului de carte și evidenței împrumuturilor și retururilor.

Aplicația este concepută pentru a facilita activitatea bibliotecarului prin organizarea informațiilor despre cărți și cititori, precum și prin simplificarea operațiilor de administrare a bibliotecii.

## 2. Scopul proiectului

Scopul proiectului este realizarea unui prototip interactiv al unei aplicații desktop, cu o interfață intuitivă și funcționalități destinate gestionării unei biblioteci.

## 3. Funcționalități principale

Aplicația propusă include următoarele funcționalități:

- Vizualizarea catalogului de cărți.
- Căutarea cărților după titlu sau autor.
- Filtrarea cărților după categorie și disponibilitate.
- Înregistrarea unei cărți noi.
- Modificarea și ștergerea informațiilor despre cărți.
- Înregistrarea împrumuturilor.
- Înregistrarea retururilor.
- Evidența cititorilor.

## 4. Interfața grafică

Prototipul interactiv este proiectat în Figma și conține trei ecrane principale:

### 4.1. Catalogul principal al cărților
Permite vizualizarea cărților existente, căutarea și filtrarea acestora, precum și accesarea funcțiilor de administrare.

### 4.2. Înregistrarea unei cărți noi
Conține un formular pentru introducerea informațiilor despre o carte: titlu, autor, editură, an de publicare, categorie și ISBN.

### 4.3. Înregistrarea unui împrumut/retur
Permite selectarea cititorului și a cărții, completarea datelor și înregistrarea operațiunilor de împrumut sau retur.

## 5. Arhitectura modulară

Aplicația este proiectată pe baza unei arhitecturi modulare, organizată în trei componente principale:

```text
+-----------------------------+
|     INTERFATA GRAFICA       |
|            GUI              |
+-----------------------------+
              |
              v
+-----------------------------+
|      LOGICA APLICATIEI      |
|                             |
|  Gestionare carti           |
|  Validare date              |
|  Imprumuturi si retururi    |
+-----------------------------+
              |
              v
+-----------------------------+
|        STRATUL DE DATE      |
|                             |
|  Carti                      |
|  Cititori                   |
|  Imprumuturi                |
+-----------------------------+
```

**Interfața grafică (GUI)** – permite utilizatorului să interacționeze cu aplicația.

**Logica aplicației** – gestionează operațiile, verifică datele și aplică regulile de funcționare.

**Stratul de date** – organizează și păstrează informațiile despre cărți, cititori și împrumuturi.

## 6. Diagrama UML – Use Case

Diagrama UML prezintă interacțiunea bibliotecarului cu principalele funcționalități ale aplicației.

Diagrama este disponibilă în directorul `diagrams/`.

## 7. Prototipul Figma

Prototipul interactiv al aplicației poate fi accesat prin următorul link:

**[Accesează prototipul Figma](https://www.figma.com/proto/RQZONjgsj9wDp1vxfh8d7W/bibliotecaa?node-id=4-130&p=f&t=f8LpVJO00KOwlDiQ-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)**

Prototipul include cele trei ecrane principale conectate prin intermediul funcției Prototype din Figma.

## 8. Structura repository-ului

```text
Gestiune-Biblioteca/
│
├── docs/
│   ├── Documentatia-proiectului.md
│   └── Arhitectura-aplicatiei.md
│
├── diagrams/
│   └── Diagrama-UML.png
│
├── prototype/
│   └── Prototip-Figma.pdf
│
└── README.md
```

## 9. Instrumente utilizate

- **Figma** – proiectarea interfeței grafice și realizarea prototipului interactiv.
- **Draw.io** – elaborarea diagramei UML.
- **Git** – controlul versiunilor.
- **GitHub** – gestionarea repository-ului și integrarea modificărilor prin Pull Request.

## 10. Controlul versiunilor

Pentru gestionarea proiectului este utilizat Git și platforma GitHub.

A fost prevăzută o ramură separată pentru adăugarea prototipului și a diagramei UML, iar modificările sunt integrate în ramura principală `main` prin intermediul unui Pull Request.

## 11. Concluzie

Proiectul „Gestionarea unei biblioteci” prezintă procesul de proiectare a unei aplicații desktop destinate administrării cărților și evidenței împrumuturilor.

Prin realizarea prototipului interactiv, a diagramei UML și a documentației tehnice sunt demonstrate etapele principale de proiectare, organizare și gestionare a unui proiect software.

---

**Proiect realizat în scop educațional.**
