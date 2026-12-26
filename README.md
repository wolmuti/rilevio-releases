# Rilevio

Inventario automatico degli asset IT, da installare sul proprio server. Scopre i dispositivi della rete, ne legge
hardware e software, controlla sicurezza, garanzie e licenze, distribuisce programmi.

Questo repository contiene solo i file per installare e aggiornare Rilevio (pagina **Releases**). Si aggiorna da solo
a ogni nuova versione: non serve nessun accesso o token.

## Installazione

Scegli in base a dove vuoi installarlo. Al primo accesso dal browser crei l'utente amministratore.

| Dove | Come |
|---|---|
| **Windows** (PC o server) | Scarica `Rilevio-<versione>-setup.exe` dall'[ultima versione](https://github.com/wolmuti/rilevio-releases/releases/latest) e avvialo. |
| **Macchina virtuale** (VMware, Hyper-V, Proxmox, VirtualBox) | Scarica dalla pagina [Macchina virtuale](https://github.com/wolmuti/rilevio-releases/releases/tag/v1.4.2) il file `.ova` (VMware, VirtualBox), `-hyperv.zip` (Hyper-V) o `.qcow2` (Proxmox, KVM), importalo e accendi la macchina: la console mostra l'indirizzo da aprire. Il file non si rifà a ogni versione: contiene la 1.4.2 e dal browser, in Impostazioni → **Aggiornamenti**, passi all'ultima. |
| **Linux con Docker** (server, VM, Raspberry Pi) | `curl -fsSL https://github.com/wolmuti/rilevio-releases/releases/latest/download/install.sh \| sudo sh` |
| **NAS** (Synology, QNAP) o Portainer | Scarica [`docker-compose-nas.yml`](https://github.com/wolmuti/rilevio-releases/releases/latest/download/docker-compose-nas.yml) e incollalo così com'è come nuovo progetto in Container Manager / Container Station / Portainer. Poi apri `http://<indirizzo-del-NAS>:8090`. Per tenere i dati in una cartella tua (visibile e da salvare con il backup del NAS) usa invece [`docker-compose-nas-cartella.yml`](https://github.com/wolmuti/rilevio-releases/releases/latest/download/docker-compose-nas-cartella.yml). Passo per passo: [guida PDF](https://github.com/wolmuti/rilevio-releases/releases/latest/download/Guida-Rilevio-NAS.pdf). |

## Aggiornamento

- **Windows, macchina virtuale, Linux con `install.sh`**: Impostazioni → **Aggiornamenti** → *Aggiorna alla versione …*. Dati,
  configurazione e password restano. Da riga di comando su Linux: `sudo rilevio update`.
- **NAS e Portainer**: stesso pulsante, eseguito dal servizio `updater` del file `docker-compose-nas.yml`. Se hai
  installato con un file più vecchio, una volta sola sostituisci il contenuto del progetto con quello nuovo e ricrealo:
  i dati restano.

Su Linux, appliance e NAS, prima di aggiornare Rilevio fa un backup (se in Impostazioni → **Backup** è impostata la
password) e, se la nuova versione non parte, rimette da solo quella di prima.

## Segnalazioni

Per segnalare un problema o proporre un suggerimento usa Amministrazione → **Segnalazioni** dentro Rilevio, oppure
scrivi a **support@wolmuti.com**. Non è un servizio di assistenza: le segnalazioni si leggono tutte e servono a
correggere i problemi e migliorare Rilevio. Se hai trovato un problema di
sicurezza, scrivi con oggetto «Sicurezza Rilevio» e non pubblicarlo altrove finché non c'è una correzione.
