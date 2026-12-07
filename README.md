# P5.1 · Pràctica: Organitza un viatge amb Google (0228 · RA5)

* **Alumne:** Jean Pierre Velasco
* **Professorat:** Rusben (Rubén Arroyo)
* **Calendari:** `CALENDARI_JEAN_PIERRE_VELASCO`
* **Dates del viatge:** 22/11/2026 – 28/11/2026 (7 dies)
* **Pressupost màxim:** 1.500 €

---

## Fase 1: El correu

### 1.1 Llistat de sis eines de Google
| Eina | Propòsit | Públic objectiu (Target) |
| :--- | :--- | :--- |
| **Gmail** | Gestió de correu electrònic, filtres, etiquetes i comunicació professional. | Particular, estudiants i empreses. |
| **Google Calendar** | Planificació d'esdeveniments, cites, recordatoris i agendes compartides. | Equips de treball, centres educatius i ús personal. |
| **Google Maps** | Navegació GPS, càlcul de rutes, parades i ubicacions geogràfiques. | Viatgers, transportistes i usuaris mòbils. |
| **Google Sheets** | Fulls de càlcul per a pressupostos, fórmules, taules i anàlisi de dades. | Administratius, estudiants i gestors de projectes. |
| **Google Drive** | Emmagatzematge al núvol, sincronització i compartició d'arxius. | Usuaris domèstics, centres educatius i empreses. |
| **Google Tasks** | Gestió de llistes de tasques pendents amb dates límit integrades. | Estudiants i professionals que organitzen feines diàries. |

### 1.2 Diferència entre IMAP i POP3
**IMAP** sincronitza els correus directament amb el servidor en temps real: si llegeixes, esborres o etiquetes un missatge des d'un dispositiu, el canvi es reflecteix a tots els altres i els correus es mantenen al servidor. En canvi, **POP3** descarrega els missatges al dispositiu local i, per defecte, els esborra del servidor, fent que només estiguin disponibles en aquell equip.

### 1.3 Configuració d'etiquetes, filtres i resposta automàtica
* Etiqueta `institut` en color verd, 5 filtres configurats (`puig`, `publicitat`, 2 professors importants i `viatge`) i resposta automàtica (`Estic de vacances!`).
![Configuració Gmail](captures/f1_f2_gmail_config.png)

![Filtres de Gmail](captures/f1_filtres.png)

---

## Fase 2: Comprovar l'accés

### 2.1 Paràmetres d'accés IMAP i SMTP (Gmail)
| Servei | Servidor | Port | Xifratge / Seguretat | Autenticació |
| :--- | :--- | :--- | :--- | :--- |
| **IMAP (Entrada)** | `imap.gmail.com` | `993` | SSL/TLS | Contrasenya / OAuth2 |
| **SMTP (Sortida)** | `smtp.gmail.com` | `465` (SSL) / `587` (STARTTLS) | SSL/TLS o STARTTLS | Obligatòria |

### 2.2 Prova entre dues sessions i capçaleres (SPF, DKIM, DMARC)
* **SPF (Sender Policy Framework):** Indica quins servidors de correu tenen permís per enviar missatges en nom del domini remitent (`PASS`).
* **DKIM (DomainKeys Identified Mail):** Afegeix una signatura criptogràfica al missatge per garantir que no s'ha modificat durant el trànsit (`PASS`).
* **DMARC:** Defineix la política que ha de seguir el servidor receptor si fallen SPF o DKIM i evita la suplantació d'identitat (`PASS`).

![Prova entre comptes](captures/f2_prova_correus.png)
![Capçaleres SPF DKIM DMARC](captures/f2_capcaleres.png)

### 2.3 Llista de proves del correu (10 proves)
| # | Prova realitzada | Resultat esperat | Estat |
| :---: | :--- | :--- | :---: |
| 1 | Creació etiqueta `institut` color verd | Apareix al menú lateral en verd | OK |
| 2 | Filtre paraula `puig` → etiqueta `institut` | El correu rep l'etiqueta automàticament | OK |
| 3 | Filtre `publicitat` → `Promocions` (ometre entrada) | No apareix a la safata principal | OK |
| 4 | Filtre Professor 1 → marcar com a important | Marca groga d'important activa | Pendent |
| 5 | Filtre Professor 2 → marcar com a important | Marca groga d'important activa | Pendent |
| 6 | Resposta automàtica de vacances activa | Respon `Estic de vacances!` | OK |
| 7 | Verificació estat accés IMAP al compte | Estat comprovat a la configuració | OK |
| 8 | Enviament de correu des de compte secundari | Arriba correctament al compte del centre | OK |
| 9 | Resposta des del compte del centre | El compte secundari rep la resposta | OK |
| 10 | Inspecció de capçaleres originals | SPF, DKIM i DMARC verificats (`PASS`) | OK |

---

## Fase 3: El viatge (Maps, Pressupost i Calendari)

### 3.1 Enllaços del projecte
* **Ruta de Google Maps (7 dies, anada i tornada):** [https://maps.app.goo.gl/adV7BHVirNhBpnro6](https://maps.app.goo.gl/adV7BHVirNhBpnro6)
* **Full de càlcul del pressupost (Google Sheets):** `https://docs.google.com/spreadsheets/d/1APuTFVpBs0KL7sHNmwqpcJU-yvTjTKQXD1LzY7F7F1E/edit?usp=sharing`

### 3.2 Explicació de la funció `IF` al pressupost
La funció `=IF(B5<=1500; "Dins del pressupost"; "T'has passat")` avalua una condició lògica en tres parts:
1. **Condició (`B5<=1500`):** Comprova si la cel·la del cost total (`B5`) és menor o igual a 1.500 €.
2. **Valor si és cert (`"Dins del pressupost"`):** Text que mostra si no superem el límit.
3. **Valor si és fals (`"T'has passat"`):** Avís que mostra si la suma supera els 1.500 €.

![Full de càlcul pressupost](captures/f3_pressupost.png)

### 3.3 Captures del calendari (`CALENDARI_JEAN_PIERRE_VELASCO`)
![Calendari propi](captures/f3_calendari_propi.png)
![Calendari compartit](captures/f3_calendari_compartit.png)

![Calendari vist pel company](captures/f3_calendari_company.png)
![Invitació amb resposta](captures/f3_invitacio.png)
![Llista de tasques](captures/f3_tasques.png)

---

## Fase 4: Permisos, seguretat i proves del calendari

### 4.1 Verificació en dues passes (2FA)
![Verificació en dos passos](captures/f4_2fa.png)

![Permisos del full de càlcul](captures/f4_permisos_full.png)

![Permisos del full de càlcul](captures/f4_permisos_full.png)

### 4.2 Pregunta sobre permisos de compartició
**Quina diferència hi ha entre compartir el full amb «qualsevol que tingui l'enllaç» i amb persones concretes, i quina has triat i per què?**

* **Diferència:** Compartir amb *«qualsevol que tingui l'enllaç»* fa que l'arxiu sigui accessible per a qualsevol persona a Internet que rebi la URL sense necessitat d'iniciar sessió ni identificar-se. En canvi, compartir amb *«persones concretes»* (accés restringit) limita l'obertura únicament als comptes de correu autoritzats explícitament.
* **Opció triada i motiu:** He triat compartir-lo **amb persones concretes** (el correu del professorat amb permís de **lector / veure**) per garantir la privacitat i seguretat de les dades, assegurant que només el docent pugui consultar el pressupost sense risc de modificacions accidentals ni filtracions externes.

### 4.3 Llista de proves del calendari i pressupost (10 proves)
| # | Prova realitzada | Resultat esperat | Estat |
| :---: | :--- | :--- | :---: |
| 1 | Ruta a Google Maps de 7 dies (anada i tornada) | Inici i final a Barcelona amb parades coherents | OK |
| 2 | Fórmules SUMA i `IF` al full de càlcul | Calcula el total i mostra `"Dins del pressupost"` | OK |
| 3 | Compartició del full amb el professorat | Accés només de lectura (`Veure`) | OK |
| 4 | Creació del calendari `CALENDARI_JEAN_PIERRE_VELASCO` | Apareix al llistat de calendaris propis | OK |
| 5 | Esdeveniments dels 7 dies (22 al 28 nov 2026) | Cada dia té lloc, descripció i activitats | OK |
| 6 | Esdeveniment repetit diari ("Revisar la maleta") | Es repeteix cada dia i finalitza el 28/11/2026 | OK |
| 7 | Invitació a l'esdeveniment de sortida | El convidat rep la invitació i respon | OK |
| 8 | Recordatori el dia abans de sortir (21 nov) | Notificació programada abans del viatge | OK |
| 9 | Tres tasques a Google Tasks amb data límit | Bitllets, allotjament i maleta amb venciment | OK |
| 10 | Revisió de permisos i verificació en 2 passes | Sense permisos sobrants i 2FA actiu al compte | OK |
