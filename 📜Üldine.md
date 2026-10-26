# Mis on Yodeck ja kuidas see töötab?

Yodeck on pilvepõhine digitaalsete ekraanide haldamise tarkvara (digital signage). See võimaldab hallata ja kuvada meediat kaughalduse teel mis tahes ekraanil, olles mugavaks tööriistaks nii sisekommunikatsioonis kui ka avaliku info jagamisel.
## Milleks peamiselt Yodecki kasutatakse?

    * Sisekommunikatsioon: Olulised teated, meeldetuletused ja sündmused meeskonnale.

    * Andmed ja mõõdikud: Reaalajas uuenevad dashboard'id, KPI-d ja töögraafikud.

    * Turundus ja info: (Kui ekraanid on avalikes ruumides) Kampaaniad, suunaviidad, külastajatele mõeldud teave.

## Kuidas süsteem tehniliselt toimib?

Yodecki ökosüsteem koosneb kolmest peamisest osast:

     1. Veebiportaal (Yodeck Portal):
     Keskne juhtpaneel aadressil [app.yodeck.com](https://app.yodeck.com/). Selles keskkonnas toimub kogu sisuloome. Siin laetakse üles failid, tehakse ekraanipaigutused (Layouts), luuakse esitusloendid (Playlists) ja määratakse ajakavad (Schedules).

     2. Yodeck Player (Mängija):
     Ekraani taha paigaldatud väike arvuti (tavaliselt Raspberry Pi), mis ühendatakse ekraaniga HDMI-kaabli abil. Mängija vajab toimimiseks voolutoidet ja internetiühendust (WiFi või LAN).

     3. Ekraan (Display):
     Tavaline monitor, teler või professionaalne ekraan, mis kuvab pilti.

### Tööprotsess lühidalt:

Kui teed veebiportaalis muudatuse ja vajutad "Push to Screens* ", saadab portaal käsu ekraani taga olevale mängijale. Mängija laeb uued failid internetist alla ja hakkab neid ette mängima. Kui meedia on alla laetud, suudab mängija sisu näidata ka siis, kui internetiühendus peaks ajutiselt katkema.