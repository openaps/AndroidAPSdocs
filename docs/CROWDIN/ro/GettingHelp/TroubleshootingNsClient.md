(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Depanare NSClient

NSClient relies on stable communication with Nightscout. An unstable connection leads to synchronization errors and high data usage.

If nobody is following you on Nightscout you can choose to pause NSClient to save battery life or you can choose to setup NSClient so that it only connects when on Wi-Fi and/or during charging.

* How to detect an unstable connection?

Open the NSClient screen (**Configuration** > **Communication** > **NSClientV3** > **Open plugin**) and watch the **Status** and the log. With websockets enabled, the status should stay "connected", with almost no reconnection messages in the log. If you see many reconnections, then there is a problem.

* Repornire

As a first step, restart Nightscout and then your phone to see if the issue is permanent.

If your Nightscout is hosted on Heroku, you can restart Nightscout by: Logging into Heroku, click on your nightscout app name, click on the 'More' menu, then 'Restart all dynos'.

For other hosts, please follow your hosts guidance documentation.

* Probleme cu telefonul

Android poate pune telefonul în modul de repaus. Check if you have an exception for AAPS in your phones power options to allow it to run in the background all the time.

Verificați din nou NSClient într-un loc cu semnal de rețea puternic.

Try another phone.

* Nightscout

If your site is hosted on Azure, many people have found that connection issues have improved since moving to Heroku.

A workaround to connection issues in Azure is to set in Application settings HTTP protocol to 2.0 and Websockets to ON

    {admonition} Controlul de la distanță are nevoie de websockets
    :class: important
    Websockets sunt **obligatorii** pentru controlul de la distanță din **AAPSClient**, pe ambele telefoane. Dacă conexiunea websocket se întrerupe mereu, controlul de la distanță nu funcționează. Sincronizarea datelor funcționează în continuare, dar mai lent. Serverul (hostul) dumneavoastră Nightscout trebuie să accepte websockets.

* No BG reading from Nightscout

Dacă **AAPS** se conectează corect la Nightscout, dar glicemia apare ca N/A: în [setările NSClientV3](#Preferences-nsclient), deschideți **Sincronizare** și activați **Primiți date CGM din NS**. This option is hidden while client control is on ([hardened mode](#client-master-control-hardened-mode)); in that case check that **NSClient BG** is selected in **Configuration** → **BG Source**.

* Dacă încă primiți o eroare...

Check the size of your database in MongoDB (or via the database size plugin in nightscout). If you are using the free tier in MongoDB, 496MB means it is full and needs to be cleaned up. [Urmați aceste instrucțiuni Nightscout pentru a verifica dimensiunea bazei de date și pentru a șterge date](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Before clearing data from your database and if you haven't already set it up, you should consider donating your AAPS data to the Open Humans project (for research). The instructions are on the [OpenHumans configuration page](../SupportingAaps/OpenHumans.md).