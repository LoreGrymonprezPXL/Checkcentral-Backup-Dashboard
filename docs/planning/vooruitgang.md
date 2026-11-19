# CheckCentral Back-up Automatisering Tracker

![Voortgang](https://geps.dev/progress/47)

**Totaaloverzicht:** `53 / 114` checks actief verdeeld over 21 contractklanten + 1 interne PoC-omgeving.

**Legende:**
- `[x]` **Actief in CheckCentral** — Volledig gekoppeld via API of unieke e-mailalias
- `[~]` **Klaar voor koppeling / template** — Regels en profielen zijn klaar (AvePoint & BackupAssist)
- `[ ]` **Nog te analyseren / koppelen** — Voorbeeldmail nodig of manuele configuratie

---

### Voortgang per Softwarepakket

| Software | Methode | Status | Voortgang (Klantgroepen / Checks) |
| :--- | :--- | :--- | :--- |
| **N-able Cove** | Direct Integration (API) | Actief (100%) | 15 / 15 groepen actief (34 checks live) |
| **Intern (PoC)** | E-mail / API | Actief (100%) | 8 / 8 checks actief |
| **Nakivo** | E-mail | Actief (100%) | 1 / 1 check actief (VMware backup job) |
| **Proxmox & Scripts** | E-mail | In uitrol (75%) | 3 / 4 checks actief (Hypervisor, Robocopy, Access Control; Xcopy open) |
| **AvePoint (M365)** | E-mail (Notificatieprofiel klaar) | In uitrol (64%) | 7 / 11 groepen actief in CC (4 enkel nog linken) |
| **Iperius** | E-mail | In uitrol (25%) | 1 / 4 groepen actief (2 / 8 checks live) |
| **BackupAssist** | E-mail (Template klaar) | In uitrol (14%) | 2 / 14 groepen actief (6 / 34 checks live) |
| **Synology** | E-mail | Te starten (0%) | 0 / 6 groepen actief (0 / 6 checks) |
| **Veeam** | E-mail | Te starten (0%) | 0 / 3 groepen actief (0 / 12 checks) |
| **Acronis** | E-mail / API | Te starten (0%) | 0 / 1 groep actief (0 / 4 checks) |

---

### Detailoverzicht per Omgeving (Geanonimiseerd)

#### Intern (Stagebedrijf — PoC Voltooid) — `8/8` ✅
- [x] **BackupAssist** — `SRV-02 (System Protection)` (1 - Externe HDD)
- [x] **BackupAssist** — `SRV-02 (Full Backup)` (1 - NAS)
- [x] **PowerShell Robocopy** — `SRV-05 (Bedrijfsapplicatie)` (1 - Script)
- [x] **BackupNet2Access** — `SRV-02 (Toegangscontrole)` (1 - Script)
- [x] **Nakivo** — `VMware backup job (SRV-01 & SRV-05)` (1 - VM)
- [x] **Proxmox** — `PVE-01` (1 - Hypervisor)
- [x] **AvePoint** — `M365 (All)` (1 - Cloud)
- [x] **N-able Cove** — `SRV-02 (Data)` (1 - Cloud - API)

#### Klant 01 — `12/12` ✅
- [x] **N-able Cove** — `SRV-01 t.e.m. SRV-06` (6 - Cloud - API)
- [x] **BackupAssist** — `SRV-01 t.e.m. SRV-04` (4 - NAS)
- [x] **Iperius** — `File backup + VM backup` (2 - NAS)

#### Klant 02 — `2/4`
- [x] **N-able Cove** — `SRV-01 (Files + System State)` (1 - Cloud - API)
- [x] **AvePoint** — `M365 (Full Suite)` (1 - Cloud)
- [~] **BackupAssist** — `SRV-01 (System Protection)` (1 - NAS-01)
- [ ] **Synology Hyper Backup** — `NAS2NAS replicatie (NAS-01 -> NAS-02)` (1 - NAS)

#### Klant 03 — `2/4`
- [x] **N-able Cove** — `SRV-01 + SRV-02 (Data)` (2 - Cloud - API)
- [~] **BackupAssist** — `SRV-02 (Archive backup - wekelijks)` (1 - USB)
- [ ] **Xcopy** — `SRV-01 (Differential)` (1 - Script)

#### Klant 04 — `0/3`
- [~] **BackupAssist** — `SRV-01 (File Protection)` (1 - NAS)
- [~] **BackupAssist** — `SRV-01 (System Protection)` (1 - NAS)
- [ ] **Synology** — `NAS-01 (NAS2NAS)` (1 - NAS)

#### Klant 05 — `2/12`
- [x] **N-able Cove** — `SRV-01 + SRV-02 (Files + System State)` (2 - Cloud - API)
- [~] **AvePoint** — `M365 (Full Suite)` (1 - Cloud - Enkel nog linken in CC)
- [~] **BackupAssist** — `SRV-01 + SRV-02 (SQL)` (2 - NAS)
- [ ] **Synology** — `NAS2NAS naar Offsite NAS` (1 - Offsite NAS)
- [ ] **Veeam** — `SRV-01 t.e.m. SRV-06` (6 - NAS)

#### Klant 06 — `3/5`
- [x] **N-able Cove** — `SRV-01 + SRV-02 (Files + System State + SQL)` (2 - Cloud - API)
- [x] **AvePoint** — `M365 (Exchange, OneDrive)` (1 - Cloud)
- [ ] **Iperius** — `SRV-01 + SRV-02` (2 - NAS)

#### Klant 07 — `4/11`
- [x] **N-able Cove** — `SRV-01 t.e.m. SRV-04 (Files + System State)` (4 - Cloud - API)
- [~] **BackupAssist** — `SRV-01 (File + System Protection)` (1 - NAS)
- [~] **BackupAssist** — `SRV-01 t.e.m. SRV-04 (System Protection)` (4 - NAS)
- [~] **BackupAssist** — `SRV-02 + SRV-03 (SQL)` (2 - SQL)

#### Klant 08 — `0/2`
- [~] **BackupAssist** — `SRV-01 (System Protection)` (1 - NAS)
- [~] **BackupAssist** — `SRV-01 (File Protection)` (1 - USB)

#### Klant 09 — `0/9`
- [~] **BackupAssist** — `Daily Backup Local NAS & Remote NAS (SRV-02 + SRV-03)` (4 - NAS)
- [ ] **Veeam** — `SRV-01 t.e.m. SRV-05` (5 - NAS)

#### Klant 10 — `1/2`
- [x] **AvePoint** — `M365` (1 - Cloud)
- [ ] **Iperius** — `LT-01 (Manuele back-up)` (1 - USB)

#### Klant 11 — `1/2`
- [x] **N-able Cove** — `SRV-01 (Files + System State)` (1 - Cloud - API)
- [~] **AvePoint** — `M365` (1 - Cloud - Enkel nog linken in CC)

#### Klant 12 — `4/5`
- [x] **N-able Cove** — `SRV-01 t.e.m. SRV-03 + WS-01` (4 - Cloud - API)
- [~] **AvePoint** — `M365` (1 - Cloud - Enkel nog linken in CC)

#### Klant 13 — `0/1`
- [ ] **Synology** — `Network backup naar Offsite NAS` (1 - Offsite NAS)

#### Klant 14 — `0/4`
- [ ] **Synology** — `SRV-01 naar Offsite NAS` (1 - Offsite NAS)
- [~] **BackupAssist** — `SRV-01 (Data)` (1 - NAS)
- [~] **BackupAssist** — `SRV-01 (SQL)` (1 - SQL)
- [ ] **Veeam** — `SRV-02 naar SRV-01` (1 - Lokaal)

#### Klant 15 — `2/3`
- [x] **N-able Cove** — `SRV-01 (Data)` (1 - Cloud - API)
- [x] **AvePoint** — `M365 (Full Suite)` (1 - Cloud)
- [~] **BackupAssist** — `SRV-01 naar NAS` (1 - NAS)

#### Klant 16 — `1/2`
- [x] **N-able Cove** — `SRV-01` (1 - Cloud - API)
- [~] **AvePoint** — `M365 (Full Suite)` (1 - Cloud - Enkel nog linken in CC)

#### Klant 17 — `2/6`
- [x] **N-able Cove** — `SRV-01 + SRV-03` (2 - Cloud - API)
- [~] **BackupAssist** — `SRV-01 t.e.m. SRV-03 (System Protection)` (3 - NAS)
- [~] **BackupAssist** — `SRV-02 naar SRV-01` (1 - Lokaal)

#### Klant 18 — `1/1` ✅
- [x] **AvePoint** — `M365` (1 - Cloud)

#### Klant 19 — `5/8`
- [x] **N-able Cove** — `SRV-01 t.e.m. SRV-04 + LT-01` (5 - Cloud - API)
- [ ] **Iperius** — `SRV-01 t.e.m. SRV-03` (3 - NAS)

#### Klant 20 — `0/5`
- [ ] **Synology** — `NAS2NAS replicatie` (1 - NAS)
- [ ] **Acronis** — `WS-01 + WS-02 + LT-01 + LT-02` (4 - Workstations naar NAS)

#### Klant 21 — `3/5`
- [x] **N-able Cove** — `SRV-01 + SRV-02` (2 - Cloud - API)
- [x] **AvePoint** — `M365 (Full Suite)` (1 - Cloud)
- [~] **BackupAssist** — `SRV-01 + SRV-02` (2 - NAS)
