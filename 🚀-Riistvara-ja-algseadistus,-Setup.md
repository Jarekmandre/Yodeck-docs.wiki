# Tarkvaraline ettevalmistus

### Vajalikud asjad:
 1. Arvuti
 2. Interneti ühendus
 3. SD kaardiluger (võib olla mõnel arvutil sisse ehitatud)
 4. Soovituslikult 16+ GB micro SD kaart (võib minna ka vaja adapter'i kui lugejal pole micro SD kaardiluger)

### .img faili _flash_'imine SD kaardile

 1. Lae alla ja pakilahti .zip fail kus asub Yodeck'i image [Viimane versioon (2024-05-16)](https://player-image.yodeck.com/RaspberryPi_Yodeck.zip)
 2. Nüüd kui sul on su .img fail olemas siis tuleb sul valiku koht kas kasutada BalenaEtcher'it või Raspberry Pi Imager'i, mis nende vahe on? Praeguses situatsioonis ütleks, et väga pole kuid see on nüüd sinu valik.

### Variant A: Flashimine Raspberry Pi Imageriga

Raspberry Pi Imager on ametlik ja väga mugav tööriist, mis suudab Yodecki faili otse mälukaardile kirjutada. [Raspberry Pi Imager alla laadimine](https://www.raspberrypi.com/software/)

  1. Valmista ette kaardilugeja: Pista MicroSD-kaart arvuti kaardilugejasse.

  2. Ava tarkvara: Käivita arvutis Raspberry Pi Imager.

  3. Vali seade: Klõpsa nupul Choose Device ja vali oma Raspberry Pi mudel (nt Raspberry Pi 4 või Raspberry Pi 5).

     Vali operatsioonisüsteem:

        3.1. Klõpsa Choose OS.

        3.2. Keri menüü allapoole ja vali Use custom.

        3.3. Otsi oma arvutist üles alla laaditud Yodecki .img või .zip fail.

  4. Vali mälukaart: Klõpsa Choose Storage ja vali nimekirjast oma MicroSD-kaart.

  5. Alusta kirjutamist: Klõpsa Next (ja vajadusel kinnita "Yes", et kustutada kaardilt vanad andmed).

  6. Valmis: Oota, kuni programm lõpetab kirjutamise ja kontrollimise (Verifying). Kui aken teatab "Write Successful", võid kaardi välja võtta.

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/RaspberryPiImager.png)

### Variant B: Flashimine BalenaEtcheriga

BalenaEtcher on lihtne ja kiire kolmanda osapoole programm, mis sobib hästi igat tüüpi tõmmiste flashimiseks. [BalenaEtcher alla laadimine](https://etcher.balena.io/#download-etcher)

  1. Valmista ette kaardilugeja: Pista MicroSD-kaart arvuti kaardilugejasse.

  2. Ava tarkvara: Käivita arvutis BalenaEtcher.

  3. Vali fail: Klõpsa vasakpoolsel nupul Flash from file ja vali oma arvutist Yodecki .img või .zip fail.

  4. Vali mälukaart: Klõpsa keskmisel nupul Select target ja pane linnuke oma MicroSD-kaardi ette. (Jälgi hoolikalt, et ei valiks oma arvuti kõvaketast!)

  5. Alusta flashimist: Klõpsa parempoolset nuppu Flash!. Programm küsib arvutilt administraatori õigusi – vajuta "Yes".

  6. Valmis: Oota, kuni protsendiriba jõuab lõpuni ning kuvatakse teade "Flash Complete!". Kaardi saab nüüd ohutult arvutist eemaldada.

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/BalenaEtcher.png )

# Riistvara seadistus

### Vajalikud asjad:
 1. Raspberry pi, mille SD kaardil on flash'itud peale Yodock'i image
 2. HDMI kaabel ekraani jaoks
 3. Interneti kaabel (alguseks läheb vaja, hiljem saab seadistada _Network_ seadetest kui tahad WIFI'it kasutada)
 
### Samm 1: Riistvara ühendamine
 
 1.1. Ühenda HDMI kaabel mängija ja ekraani vahele.
 
 1.2. Kui kasutad juhtmega internetti, ühenda võrgukaabel (LAN) mängijasse.

 1.3. Viimasena ühenda mängija vooluvõrku. Seade lülitub automaatselt sisse (eraldi toitenuppu ei ole).

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Player.jpg)

### Samm 2: Registreerimiskoodi ootamine

 2.1. Lülita ekraan sisse ja vali puldist õige HDMI sisend.
 
 2.2. Oota 1–3 minutit, kuni mängija alglaadimise lõpetab. Ekraanil võivad vahepeal joosta koodiread (see on normaalne).

 2.3. Kui seade saab internetiühenduse, ilmub ekraanile 8-kohaline Registration Code (registreerimiskood). (Märkus: Kui soovid kasutada WiFit, pead eelnevalt portaalis looma vastava WiFi seadetega tarkvara-tõmmise ja selle mälukaardile panema või ühendama seadmele ajutiselt klaviatuuri).

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Registration_screen.jpg)

### Samm 3: Player'i lisamine Yodeck portaali

 3.1. Logi arvutis sisse [Yodecki veebiportaali](https://app.yodeck.com/).

 3.2. Klõpsa vasakpoolses peamenüüs valikule Screens.

 3.3. Klõpsa üleval paremal olevat rohelist nuppu + Add Screen.

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Registreerimine.png)

 3.4. Vali avanenud aknas "I have a Registration Code" (või sarnane koodi sisestamise valik).

 3.5. Sisesta ekraanil nähtav 8-kohaline kood.
 
 3.6. Anna ekraanile loogiline nimi (nt "Lobby Ekraan", "Köögi menüü"), et saaksid neid hiljem süsteemis kergesti eristada.

 3.7. Veendu, et resolutsioon ja ekraani suund (Orientation - Landscape/Portrait) on õiged, ning klõpsa Save.

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Registreerimis_kood.png)
![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Nimetamine_ja_first_media.png)

### Samm 4: Esimene sünkroniseerimine

 4.1. Pärast salvestamist hakkab mängija end portaaliga siduma. See võtab paarkümmend sekundit.

 4.2. Kui seadistamine õnnestus, kaob telerist registreerimiskood ja asemele ilmub vaikimisi määratud sisu või teade, et ekraanile pole veel esitusloendit määratud.

 4.3. Edaspidi, kui lisad portaalis uue esitusloendi (Playlist), ära unusta vajutada ekraani allservas olevat oranži Push to Players nuppu.

![alt](https://github.com/Jarekmandre/Yodeck-docs/blob/main/Dashboard.png)