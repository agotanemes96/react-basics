# Cerințe pentru aplicația de învățare React

## 1. Scop

Aplicația este un ghid interactiv de învățare React pentru QA automation începători în web care cunosc Java, dar nu au experiență cu JavaScript și React.

Scopul proiectului este ca utilizatorul să:
- înțeleagă conceptele React necesare pentru dezvoltarea aplicațiilor web;
- poată aplica fiecare concept într-un exemplu practic;
- dobândească vocabularul React în limba engleză folosit în documentație și echipele tehnice;
- poată recunoaște și modifica componente React simple;
- poată explica diferența dintre JavaScript, DOM-ul browserului și React;
- poată scrie teste web de bază pentru aplicația React învățată, fără a presupune experiență inițială cu TypeScript sau framework-uri de test.

Aplicația nu este o prezentare pur teoretică. Fiecare lecție trebuie să conducă la o modificare mică, verificabilă în aplicație.

## 2. Public țintă

Utilizatorul principal:
- are experiență în Java sau într-un alt limbaj de programare;
- cunoaște concepte generale de testare și automation;
- poate fi familiarizat cu QA automation web;
- nu trebuie să presupunem că cunoaște JavaScript, Node.js, npm, JSX, DOM-ul browserului sau React;
- poate confunda sintaxa JavaScript cu sintaxa Java;
- preferă explicațiile scurte, exemplele concrete și pașii de verificare.

Publicul secundar este orice începător care dorește o introducere structurată în React.

## 3. Rezultat și format de învățare

Asistentul agent va ghida proiectul pas cu pas:
1. Va explica un singur concept sau un grup foarte mic de concepte strâns legate;
2. Va lega explicarea de concepte cunoscute din Java și QA automation, fără jargon nedeclarat;
3. Va propune o aplicație concretă a conceptului;
4. Va cere utilizatorului să încerce să realizeze modificarea; codul complet nu se generează înainte ca utilizatorul să fi încercat sau să fi cerut explicit ajutor;
5. Va verifica rezultatul împreună cu utilizatorul și va explica erorile;
6. Va continua doar după ce conceptul curent este aplicat și înțeles;
7. Nu va sări direct la concepte avansate dacă fundațiile necesare nu sunt definite.

Ordinea lecțiilor este importantă și poate fi ajustată numai dacă utilizatorul cere explicit o schimbare sau dacă o etapă anterioară nu mai este necesară.

## 4. Domeniul de învățare obligatoriu

Aplicația și curriculumul trebuie să acopere următoarele aspecte:

### 4.1. Fundații JavaScript
- valori și tipuri: string, number, boolean, null și undefined;
- let, const și diferența față de const din Java;
- funcții tradiționale și arrow functions;
- obiecte și proprietăți;
- array-uri și metode esențiale;
- template literals;
- destructuring;
- spread și rest;
- operators and comparisons;
- module și import/export;
- asyncronism de bază, inclusiv Promise și async/await;
- null și optional chaining;
- echivalențe utile cu Java, fără afirmarea că limbajele sunt identice.

### 4.2. Fundații React
- ce este React și ce problemă rezolvă;
- component-based architecture;
- JSX și diferența față de HTML;
- functional components;
- props și children;
- state și evenimente;
- rendering și re-rendering;
- hooks, în special useState și useEffect;
- derived state și ridicarea stării;
- controlled și uncontrolled inputs;
- liste și keys;
- conditional rendering;
- formulare;
- lifting state up;
- component composition;
- separation of concerns;
- reuse și prop drilling;
- Context API la nivel introductiv;
- reducer și useReducer la nivelul necesar unui începător;
- refs și imperative DOM access la nivel introductiv;
- efecte, cleanup și dependențe;
- Strict Mode și StrictMode development behaviour;
- proiectare orientată spre accessibility;
- gestionarea erorilor și loading/empty/error states;
- rendering on the server și concepte moderne, într-o etapă ulterioară.

### 4.3. Ecosistem și aplicații reale
- Node.js și npm ca instrumente de proiect, nu ca limbaje;
- Vite sau alt toolchain explicit ales;
- entry point, component tree și build;
- development server;
- ESLint și reguli de bază;
- environment variables;
- dezvoltare pe proiecte locale;
- API calls și async UI;
- routing la nivel introductiv;
- React 19 practici moderne unde sunt relevante;
- testing: Vitest, React Testing Library și teste QA de bază;
- debugging în browser și React DevTools;
- coding conventions și organizarea fișierelor.

## 5. Organizarea și funcționalitățile aplicației

La o etapă ulterioară, aplicația poate deveni un curriculum interactiv în React. MVP-ul recomandat include:
- o pagină de lecții cu progres vizibil;
- o lecție activă cu explicație scurtă și obiectiv;
- exemple de cod minim și explicate;
- exerciții cu pași verificabili;
- un glosar cu termeni React în engleză și explicații în română;
- un sandbox de modificări mici;
- un scenariu ilustrativ pentru concepte precum state, props și formulare;
- un traseu clar cu lecții marcate ca disponibile, în lucru și finalizate;
- accesibilitate de bază: navigare cu tastatura, heading-uri semantice, focus vizibil și culori cu contrast suficient.

Funcționalitățile nu sunt definite ca cerință fermă până când proiectul nu trece printr-o etapă de planificare înainte de implementare.

## 6. Cerințe de proces pentru agent

Toate convențiile tehnice și ale proiectului sunt centralizate în AGENTS.md.

Agentul trebuie să:
- urmeze AGENTS.md pentru orice decizie de proiect, cod, testare și documentație;
- trateze docs/requirements.md ca sursă de cerințe în limba română;
- trateze README.md și fișierele de instrucțiuni ca documente în limba engleză;
- nu editeze sau suprascrie fără motiv cerințele confirmate;
- propună întrebări clarificatoare numai când cerințele sunt ambigue;
- nu genereze aplicația completă dintr-o singură iterație;
- nu adauge biblioteci sau funcționalități înainte de a explica alegerea și de a primi acordul utilizatorului;
- separă în mod clar explicarea, exercițiul, implementarea și verificarea;
- verifică erorile și rezultatele înainte de pasul următor;
- țină codul generat în pas cu pas, astfel încât utilizatorul să poată urmări fiecare modificare;
- folosească exemple simple de QA pentru a explica concepte React, acolo unde această analogie ajută;
- nu înlocuiască înțelegerea cu memorarea;
- nu folosească TypeScript în lecțiile introductive decât dacă utilizatorul cere explicit sau proiectul ajunge la o etapă dedicată.

## 7. Restricții și limitări

- JavaScript și React sunt tehnologiile principale.
- Codul de aplicație poate începe numai după o etapă explicită de planificare și acord între utilizator și agent.
- Prima interacțiune de implementare nu trebuie să furnizeze automat un proiect complet.
- Fișierele de configurare și instruirea agenților nu sunt cod de aplicație.
- Nu sunt cerute backend propriu-zis, autentificare, baze de date sau servicii în cloud în MVP.
- Nu se presupune instalarea automată a unor tehnologii fără explicarea scopului lor.
- Asistentul nu trebuie să trateze analogiile Java-React ca echivalențe complete.

## 8. Criterii de acceptare

Proiectul va fi considerat pregătit pentru prima etapă de implementare când:
- fișierele AGENTS.md, CLAUDE.md și .github/copilot-instructions.md există și respectă sursa unică de convenții;
- README.md explică scopul proiectului și modul de lucru step-by-step în limba engleză;
- docs/requirements.md păstrează cerințele în limba română;
- planul de lecții acoperă fundațiile JavaScript, fundațiile React și ecosistemul asociat;
- metodologia de predare cere explicarea unui concept, aplicarea acestuia și verificarea înainte de continuare;
- nu există încă aplicație generată în afara acestei inițializări documentare.

Proiectul va fi considerat complet la nivelul MVP-ului numai după ce curriculumul implementat permite utilizatorului să urmeze lecțiile, să modifice exemplul și să înțeleagă conceptele din secțiunile 4.1–4.3 într-o măsură verificabilă.
