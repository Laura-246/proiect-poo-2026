# proiect-poo-2026

## Arhitectură

### Diagrama de clase v1
![Diagrama de clase v1](docs/DIAGRAME_UML.jpeg)


## Împărțirea muncii

### Tabelul propus (Săptămâna 12)

| Membru | Zonă principală | Funcționalități (F / R) | Clase și metode asumate | Componente tehnice |
| :--- | :--- | :--- | :--- | :--- |
| **Mălina** | Filme, săli, proiecții și polimorfism | **F2**, **F3**, **R4** | `Film`, `Sala`, `Proiectie`, `TipProiectie`, `ProiectieStandard`, `Proiectie3D`, `ProiectieVIP`<br>Din `Cinema`: `AdaugaProiectie()` | **Polimorfism (A3):** ierarhia `TipProiectie`<br>**Wrapper consolă (A6):** `IUserInterface`, `ConsolaUI` |
| **Laura** | Rezervare, plată, anulare și persistență | **F4**, **F5** *(achitare)*, **F6**, **R1**, **R3** | `Rezervare` *(creare, calcul preț, `Achita()`, `Anuleaza()`)*<br>Din `Cinema`: `RezervaLocuri()`, salvare și încărcare date | **Persistență & wrapper fișiere (A5, A6):** `IStorage`, `JsonStorage` |
| **Bianca** | Autentificare, ciclul de viață, istoric și rapoarte | **F1**, **F5** *(expirare — R2)*, **F7**, **F8**, **F9** | `Utilizator`, `Rol`, `StatusRezervare`, `Program` *(meniuri)*<br>Din `Cinema`: `Autentifica()`, `GenereazaRaport()`, istoric rezervări<br>Din `Rezervare`: `Onoreaza()`, `VerificaExpirare()` și validarea tranzițiilor | **Ciclul de viață (A4):** statusuri și validarea tranzițiilor<br>**Flux aplicație:** meniurile pe roluri în `Program` |

### Modificări ulterioare
*(Se completează separat doar dacă apar schimbări după aprobarea din săptămâna 12, cu motivul fiecărei modificări.)*
