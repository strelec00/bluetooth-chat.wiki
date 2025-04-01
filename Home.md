# Aplikacija za razmjenu poruka putem Bluetooth-a

## Opis projekta
Naša aplikacija omogućuje obostranu razmjenu tekstualnih poruka između dva Android uređaja u stvarnom vremenu putem Bluetooth veze, bez potrebe za internetom. Cilj je pružiti brz, pouzdan i jednostavan alat za komunikaciju.

## Glavne funkcionalnosti
- **Bluetooth veza**: Pouzdana uspostava veze između dva uređaja u bliskom dometu.
- **Razmjena poruka**: Obostrano slanje i primanje tekstualnih poruka u stvarnom vremenu.
- **Korisničko sučelje**: Intuitivno sučelje nalik popularnim IM aplikacijama.
- **Informacije o vezi**: Prikazivanje statusa veze i njezine kvalitete u stvarnom vremenu.
- **Open-source**: Ako budemo zadovoljni kvalitetom, aplikacija će biti open-source i lansirat ćemo je na F-Droid.

## Zahtjevi projekta
- **Stabilna Bluetooth veza**: Veza mora biti pouzdana i brza, s minimalnim kašnjenjima.
- **Obostrano slanje poruka**: Poruke se moraju razmjenjivati u stvarnom vremenu.
- **Intuitivno sučelje**: Sučelje mora biti jednostavno za korištenje, slično popularnim aplikacijama za razmjenu poruka.
- **Real-time informacije o vezi**: Status veze mora biti jasno prikazan korisnicima.

## Podjela uloga
### 1. **Bluetooth & Povezivanje** (2 osobe)
- **Jurica Radovic**: Low-level Bluetooth protokol, uspostava veze između uređaja.
- **Luka Krnul**: Slanje i primanje poruka putem Bluetooth-a.

### 2. **Messaging Logika** (2 osobe)
- **Jan Strelec**: Struktura poruka (tekst, ime pošiljatelja, metadata, telemetrija).
- **Luka Pavlovic**: Obrada dolaznih i odlaznih poruka, prikaz u aplikaciji.

### 3. **UI/UX Razvoj** (3 osobe)
- **Antonio Pavlovic**: Jednostavno korisničko sučelje (polje za unos, prikaz poruka).
- **Perun Vinski**: Implementacija funkcionalnosti povijesti poruka.
- **Jan Strelec**: Figma dizajn sučelja, uključujući sve ekrane i komponente aplikacije.

## Dokumentacija
### 1. **Zaduženja**
Svaka osoba u timu ima jasno definiranu ulogu koja se temelji na funkcionalnostima koje se implementiraju.

### 2. **Procesi i operativne procedure**
- Uspostava Bluetooth veze između dva uređaja.
- Slanje i primanje poruka u stvarnom vremenu.
- Prikazivanje statusa veze.
- Upravljanje poviješću poruka.

### 3. **Zahtjevi**
- **Bluetooth veza** mora biti stabilna i brza, s minimalnim kašnjenjima.
- **Poruke** trebaju biti isporučene u stvarnom vremenu, bez kašnjenja.

### 4. **Kompleksniji dijelovi koda**
- Implementacija Bluetooth protokola za povezivanje uređaja.
- Optimizacija slanja poruka kako bi se minimiziralo kašnjenje.
- Upravljanje poviješću poruka s lokalnim pohranama.

### 5. **Razriješeni problemi**
#### Problemi u kodu
- Rješenja vezana uz vezu između uređaja i optimizacija slanja poruka.
  
#### Problemi u popratnim aktivnostima
- Korištenje različitih Bluetooth protokola za različite verzije Android-a.

## WBS Struktura projekta
### 1. **Planiranje i Dokumentacija**
- **Definicija zahtjeva**: Specifikacija funkcionalnosti (UI, Bluetooth, chat), analiza konkurentnih rješenja.
- **Tehnička dokumentacija**: Dizajn arhitekture, izrada WBS-a.
- **Odabir tehnologija**: Odabir Java/Kotlin kao glavnih jezika.
- **Postavljanje GitHub repozitorija**: Kreiranje issues i postavljanje projektnog okvira.

### 2. **UI/UX Razvoj**
- **Ekrani aplikacije**: 
  - Splash screen
  - Adaptive home screen (Bluetooth uređaji, Bluetooth isključen, lista dostupnih uređaja)
  - Chat screen
  - Profile i settings screen
- **Dizajn sustava**: Komponente u Jetpack Compose, interaktivni elementi, Dark/Light mode podrška.

### 3. **Bluetooth funkcionalnost**
- **Upravljanje vezom**: Automatsko otkrivanje uređaja, pairing mehanizam, status veze.
- **Komunikacijski protokol**: Slanje/primanje poruka, enkripcija podataka, obrada grešaka.

### 4. **Backend logika**
- **Upravljanje podacima**: Lokalno spremanje profila, povijest razgovora, telemetrijska metadata.
- **Servisne komponente**: AndroidBTController, BTDataTransferService, Dependency injection.

### 5. **Testiranje**
- **Jedinični testovi** i **Integracijsko testiranje**.

### 6. **Objavljivanje i Održavanje**

## Plan za završetak
- Testiranje svih funkcionalnosti.
- Dovršavanje korisničkog sučelja.
- Priprema aplikacije za open-source i lansiranje na F-Droid.
