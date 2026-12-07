# 📚 Gestiune-Biblioteca-Desktop

Aplicație desktop destinată automatizării și gestionării activității unei biblioteci: evidența fondului de carte, administrarea cititorilor și urmărirea în timp real a împrumuturilor și retururilor.

---

## 🎯 Obiectivele proiectului

* **Centralizarea catalogului:** Căutare rapidă, filtrare după gen/autor și gestionarea stocului disponibil de volume.
* **Controlul circulației cărților:** Înregistrarea împrumuturilor, calcularea termenelor de returnare și marcarea penalizărilor/întârzierilor.
* **Interfață intuitivă:** Flux de lucru optimizat pentru bibliotecari, cu ecrane dedicate pentru catalogare și operarea împrumuturilor.

---

## 🗂️ Structura repository-ului

```text
Gestiune-Biblioteca-Desktop/
├── docs/          # Documentația tehnică, specificații funcționale și cerințe
├── diagrams/      # Diagramele UML (Use Case, Clase / ER, Activități)
├── prototype/     # Resursele și scripturile prototipului UI
└── README.md      # Prezentarea generală a proiectului
```

---

## 🏗️ Arhitectura modulară

Aplicația este structurată pe trei niveluri logice (arhitectură stratificată) pentru a separa interfața grafică de regulile de business și stocarea datelor:

```mermaid
flowchart TD
    UI["Nivelul de Prezentare (UI Desktop)\n• Catalog Cărți\n• Modal Adăugare Carte\n• Fereastră Împrumut / Retur"]
    BLL["Nivelul Logicii de Business (Services)\n• GestiuneCatalogService\n• GestiuneImprumuturiService\n• ValidareStoc & Termene"]
    DAL["Nivelul de Acces la Date (Repository)\n• CarteRepository\n• CititorRepository\n• ImprumutRepository"]
    DB[("Baza de Date Relațională\n(Cărți, Cititori, Împrumuturi)")]

    UI --> BLL
    BLL --> DAL
    DAL --> DB
```

### Descrierea modulelor
1. **Modulul Catalog (`Catalog_Carti`):** Afișarea listei de volume, căutare după titlu/ISBN/autor și verificarea disponibilității exemplarelor.
2. **Modulul Achiziții și Editare (`Modal_Carte_Noua`):** Formular validat pentru introducerea noilor titluri, editarea metadatelor și actualizarea stocului.
3. **Modulul Circulație (`Fereastra_Imprumut_Retur`):** Asocierea unui cititor cu un exemplar disponibil, stabilirea datei scadente și procesarea returnării.

---

## 📐 Diagrama UML

Diagrama ilustrează entitățile principale ale sistemului (`Carte`, `Cititor`, `Imprumut`, `Bibliotecar`) și relațiile dintre acestea.

*(Notă: Asigură-te că numele fișierului din `diagrams/` corespunde cu calea de mai jos)*

![Diagrama UML - Gestiune Bibliotecă](diagrams/uml-biblioteca.png)

---

## 🎨 Prototip UI (Figma)

Prototipul interactiv prezintă fluxul complet al aplicației desktop (ecranul principal de catalog, modalul de adăugare carte nouă și fereastra de împrumut/retur):

🔗 **[Accesează Prototipul Interactiv în Figma](https://www.figma.com/community/file/1711781623801050373)**

### Ecrane incluse în prototip
* **`Catalog_Carti`** — Vizualizarea colecției, bara de căutare și indicatorii de status (*Disponibil* / *Împrumutat*).
* **`Modal_Carte_Noua`** — Fereastră suprapusă pentru înregistrarea rapidă a unui volum nou în sistem.
* **`Fereastra_Imprumut_Retur`** — Interfață dedicată operațiunilor de predare-primire și verificării istoricului cititorului.
