# Active Directory Infrastructure, Endpoint Hardening & SOC Auditing Lab

Laboratorio pratico realizzato in ambiente virtualizzato **VMware** (`SandroServer.SorienteSRL.it`) per simulare l'infrastruttura Active Directory aziendale (**`SorienteSRL.it`**), applicare controlli di endpoint hardening tramite Group Policy e configurare l'auditing avanzato dei log di sicurezza per attività di monitoraggio **Blue Team / SOC**.

## 1. Architettura del Dominio e Gerarchia OU
* **Dominio:** `SorienteSRL.it`
* **Sistema Operativo & Ruoli:** Windows Server con Active Directory Domain Services (AD DS), DNS e Group Policy Management.
* **Struttura Unità Organizzative (OU):**
  * **Infrastruttura:** `Domain Controllers`, `Server`, `Workstations`
  * **Reparti Aziendali:** `HR`, `Risorse Umane`, `SEGRETERIA`, `RESEPTIONIST`
  * **Struttura multi-livello (`THM`):** sub-OU dedicate per `IT`, `Management`, `Marketing`, `Sales`
* **Gestione Identità:** creazione di utenze nominative di dominio (`sandro`, `luana`, `francescorossi`, `philip`, `luanalella`, `marcorossi`) e verifica della disabilitazione degli account predefiniti sensibili (`Guest` e `krbtgt`).

![Struttura Active Directory](1-struttura-ad.png)

## 2. Endpoint Hardening e Group Policy (GPO)
Progettazione, collegamento alle OU e verifica tramite **RSOP (Resultant Set of Policy)** di tre policy personalizzate:
* **`Blocco Pannello Controllo` (`SorienteSRL.it/SEGRETERIA`):** abilitazione della policy utente *Impedisci l'accesso al Pannello di controllo e a Impostazioni PC* per ridurre la superficie d'attacco e impedire modifiche non autorizzate sulle postazioni di reparto.
* **`GPO Interval` (`SorienteSRL.it/SEGRETERIA`):** riduzione dell'intervallo di aggiornamento dei Criteri di gruppo per computer a **30 minuti** (con offset casuale di **15 minuti**), garantendo una propagazione rapida delle policy di sicurezza senza sovraccaricare il Domain Controller.
* **`SOC_Audit_Policy` (`SorienteSRL.it/Domain Controllers`):** configurazione delle *Advanced Audit Policy* su esito positivo e negativo per le categorie **Gestione account utente** e **Accesso al servizio directory**.

![Group Policy Management](2-gpo-hardening.png)

## 3. Auditing dei Log e Verifica SOC (Event Viewer)
Validazione operativa del logging di sicurezza tramite generazione controllata di eventi sul Domain Controller e ispezione nel registro *Sicurezza* di Windows:
* **Event ID 4720 / 4722 / 4724 / 4726 / 4738:** tracciamento completo del ciclo di vita degli account di dominio (creazione, abilitazione, reset password, modifica ed eliminazione).
* **Event ID 4662:** monitoraggio delle operazioni eseguite sugli oggetti di Active Directory.

![Verifica Event ID 4726](3-audit-log-4726.png)

## 4. Prossimi Sviluppi
* Installazione di **Sysmon** e di un agente **Wazuh** sul Domain Controller per inoltrare i log verso un SIEM centralizzato.
* Simulazione di attacchi contro Active Directory (brute force, password spraying) e creazione di regole di detection dedicate.
