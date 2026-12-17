# Canali TV per Kodi (Firestick)

`italia.m3u` contiene 55 canali italiani gratuiti, numerati come sul
digitale terrestre e divisi in gruppi (Generalisti, Informazione, Cinema e serie,
Cultura, Intrattenimento, Bambini, Sport, Musica).

Sono solo canali in chiaro, con flussi dei canali stessi (Rai, Mediaset,
Warner Bros. Discovery, TV2000, radio-tv) presi dall'elenco pubblico Free-TV/IPTV, che contiene solo flussi ufficiali.
Funzionano dall'Italia; alcuni (Rai, Mediaset) non vanno dall'estero.

## Come metterla su Kodi

1. Kodi → Impostazioni → Add-on → Installa da repository → Client PVR →
   **PVR IPTV Simple Client** → Installa.
2. Apri l'add-on → Configura → Generale (o "Add add-on configuration"):
   - Posizione: **Percorso remoto (indirizzo Internet)**
   - URL playlist M3U: `https://viserba-lgtm.github.io/canali-tv/italia.m3u`
3. Attiva l'add-on e riavvia Kodi. I canali compaiono in **TV**.

## Se un canale smette di funzionare

I flussi cambiano indirizzo ogni tanto. In alternativa si può usare la lista
completa e aggiornata da sola: `https://raw.githubusercontent.com/Free-TV/IPTV/master/playlists/playlist_italy.m3u8`
(molti più canali, anche locali, ma non filtrata).

## Guida programmi (EPG)

IPTV Simple Client → Configura → scheda **EPG** → Posizione: Percorso remoto →
URL XMLTV: `https://epgshare01.online/epgshare01/epg_ripper_IT1.xml.gz`
