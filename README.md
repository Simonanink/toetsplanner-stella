# Toetsplanner

Een planner voor SO's en toetsen. Je vult per vak de datum en de leerstof in, en de app verdeelt het leren automatisch over leermomenten:

- **SO:** 2× 1 uur leren en 1 uur herhalen op de dag vóór het SO.
- **Toets:** 3× 1 uur leren en 2 uur herhalen op de dag vóór de toets.
- Er kunnen extra uren bij, bijvoorbeeld bij een achterstand.

De planning houdt rekening met:
- vaste activiteiten (hockey, zeilen, pianoles);
- geblokkeerde dagen (vakantie, feestdagen);
- toetsweken (dan is er 's middags meer tijd).

Je kunt leermomenten afvinken, verschuiven en printen op A4. Er zijn drie overzichten: de weekplanning, het wekenoverzicht en de stof per toets.

De app is één bestand: `index.html`. Zonder `FIREBASE_CONFIG` werkt hij alleen in de browser waarin je hem opent. Met Firebase ingesteld werken meerdere mensen samen in dezelfde planning. Zie **[INSTALLATIE.md](INSTALLATIE.md)** voor het online zetten.
