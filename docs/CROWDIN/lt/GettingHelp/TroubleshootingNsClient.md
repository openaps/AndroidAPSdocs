(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient trikčių šalinimas

NSClient veikimui reikia stabilaus ryšio su Nightscout. Dėl nestabilaus ryšio atsiranda sinchronizavimo klaidų ir naudojama daug duomenų.

Jei niekas jūsų neseka per Nightscout, galite pristabdyti NSClient ir taip taupyti bateriją. Arba galite nustatyti NSClient taip, kad jis jungtųsi tik per Wi-Fi ir (arba) tik kraunant telefoną.

* Kaip atpažinti nestabilų ryšį?

Atidarykite NSClient ekraną (**Konfigūracija** > **Ryšys** > **NSClientV3** > **Atidaryti įskiepį**) ir stebėkite lauką **Būsena** ir žurnalą. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Jei matote daug pakartotinių prisijungimų, yra problema.

* Paleisti iš naujo

Pirmiausia paleiskite iš naujo Nightscout, o tada telefoną, kad pamatytumėte, ar problema išlieka.

Jei jūsų Nightscout veikia Heroku, Nightscout galite paleisti iš naujo taip: prisijunkite prie Heroku, spustelėkite savo Nightscout programos pavadinimą, spustelėkite meniu 'More', tada 'Restart all dynos'.

Jei naudojate kitą paslaugos teikėją, vadovaukitės jo dokumentacija.

* Telefono problemos

Android gali perjungti jūsų telefoną į miego režimą. Patikrinkite, ar telefono energijos nustatymuose AAPS turi išimtį, kad galėtų visą laiką veikti fone.

Dar kartą patikrinkite NSClient ten, kur stiprus tinklo signalas.

Try another phone.

* Nightscout

Jei jūsų svetainė veikia Azure, daugelio žmonių ryšio problemos sumažėjo perkėlus ją į Heroku.

Ryšio problemas Azure galima apeiti taip: Application settings nustatykite HTTP protocol į 2.0 ir Websockets į ON

    {admonition} Nuotoliniam valdymui reikia websockets
    :class: important
    Nuotoliniam valdymui iš **AAPSClient** websockets yra **privalomi** abiejuose telefonuose. The main phone uses one only while **Allow client control** is on. Jei websocket ryšys vis nutrūksta, nuotolinis valdymas neveikia. Duomenų sinchronizacija vis tiek veikia, bet lėčiau. Jūsų Nightscout talpinimo paslauga turi palaikyti websockets.

* Iš Nightscout negaunama KG rodmenų

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Jei vis dar gaunate klaidą...

Patikrinkite savo duomenų bazės dydį MongoDB (arba per Nightscout įskiepį „database size“). Jei naudojate nemokamą MongoDB planą, 496MB reiškia, kad duomenų bazė pilna ir ją reikia išvalyti. [Vadovaukitės šiomis Nightscout instrukcijomis, kaip patikrinti duomenų bazės dydį ir išvalyti duomenis](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Prieš valydami duomenų bazę, jei dar to nepadarėte, apsvarstykite galimybę paaukoti savo AAPS duomenis projektui Open Humans (moksliniams tyrimams). Instrukcijos yra [Open Humans konfigūravimo puslapyje](../SupportingAaps/OpenHumans.md).