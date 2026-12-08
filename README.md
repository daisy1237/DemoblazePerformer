# Demoblaze Performer

Proiect RPA realizat în UiPath, folosind REFramework, care automatizează procesarea comenzilor pe Demoblaze.

## Functionalitati

- Preia comenzile validate de Dispatcher din fișierul Excel.
- Caută produsele în funcție de categorie, brand și buget.
- Adaugă produsele în coș și verifică cantitățile.
- Gestionează erorile și retry-urile pentru fiecare tranzacție.
- Validează coșul și plasează comanda.
- Actualizează statusurile în Excel și trimite raportul final prin email.

## Configurare

Setările se găsesc în `Config.json`, iar datele de autentificare sunt gestionate prin Assets în UiPath Orchestrator.

Proiectul se rulează din `Main.xaml`, cu posibilitatea de a configura numărul maxim de tranzacții procesate per rulare.
