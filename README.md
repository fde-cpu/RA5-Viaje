# P5.1 · El viatge amb Google — Itàlia

**Alumne:** Francis Jeremi de la Cruz Sepulveda

**Compte:** fde@elpuig.xeill.net

**Company de proves:** Arnau Gutiérrez Nieto (agutierrez@elpuig.xeill.net)

**Mòdul:** 0228 Aplicacions Web · RA5

**Enllaços:** [Ruta a Google My Maps](https://www.google.com/maps/d/u/0/edit?hl=ca&mid=14dTbzp4JtJU1VpnOPKkDdDhTF3OW-KY&ll=42.58455675548532%2C4.374485464343962&z=7) · [Full de càlcul del pressupost](https://docs.google.com/spreadsheets/d/14zZJxqqE7Gx1QsSuKrPXbTcshYYYlBFef14WdFK-UaY/edit?gid=0#gid=0)

---

## Fase 1: el correu

### 1. Llistat de sis eines de Google amb propòsit i públic

| Eina | Propòsit | Públic (target) | Utilitat per al viatge |
|---|---|---|---|
| Google Maps | Localitzar llocs i planificar rutes. | Qualsevol persona que viatgi o es desplaci. | Trobar monuments, restaurants i transports. |
| Google Flights | Comparar vols i preus. | Viatgers i agències de viatges. | Buscar els vols d'anada i tornada. |
| Google Hotels | Comparar allotjaments. | Viatgers que busquen on dormir. | Trobar hotels segons el pressupost. |
| Google Translate | Traduir idiomes. | Viatgers, estudiants i empreses internacionals. | Comunicar-se i entendre menús i cartells. |
| Google Calendar | Organitzar horaris i activitats. | Estudiants, professorat i equips de treball. | Crear un calendari per als set dies. |
| Google Drive | Guardar i compartir documents. | Particulars, centres educatius i empreses. | Desar reserves, bitllets i informació del viatge. |

### 2. Diferència entre IMAP i POP3

IMAP manté els correus sincronitzats al servidor i permet consultar-los des de diferents dispositius: si llegeixes, esborres o mous un correu en un, el canvi es veu a tots.
POP3 descarrega els correus al dispositiu i habitualment no sincronitza els canvis entre dispositius.
IMAP és millor si fas servir diversos dispositius; POP3 només si en fas servir un.
Ports segurs: IMAP 993 (SSL/TLS) i POP3 995 (SSL/TLS).

### 3. Etiqueta «institut» de color verd

![Etiqueta institut](images/fase1-3-etiqueta-institut.png)

### 4. Cinc filtres

| # | Criteri | Acció |
|---|---|---|
| 1 | Conté `Puig` | Aplica l'etiqueta **Institut** |
| 2 | Conté `institut` | Aplica l'etiqueta **Institut** |
| 3 | Conté `publicitat` | **Omet la safata d'entrada** i aplica l'etiqueta **Promocions** |
| 4 | De `rusben@elpuig.xeill.net` (professor) | Marca com a **important** |
| 5 | De `rarroyo2@elpuig.xeill.net` (professor) | Marca com a **important** |

![Filtres](images/fase1-4-filtres.png)

### 5. Resposta automàtica de vacances

Assumpte i missatge: **«Estic de vacances!»**. A dalt de Gmail surt la barra groga «Estic de vacances!».

![Resposta automàtica de vacances](images/fase1-5-resposta-vacances.png)

---

## Fase 2: comprovar l'accés

### 1. Accés IMAP i paràmetres de cada servei

A **Configuració → Reenviament i POP/IMAP** surt l'apartat **Accés IMAP** amb totes les opcions: l'accés IMAP és actiu. POP està inhabilitat.

![Accés IMAP](images/fase2-1-imap.png)

| Servei | Servidor | Port | Seguretat | Estat | Funció |
|---|---|---|---|---|---|
| IMAP (recepció) | imap.gmail.com | 993 | SSL/TLS | Actiu | Rebre i sincronitzar correus |
| POP3 (recepció) | pop.gmail.com | 995 | SSL/TLS | Inhabilitat | Descarregar correus a un dispositiu |
| SMTP (enviament) | smtp.gmail.com | 465 o 587 | SSL/TLS (465) o STARTTLS (587) | Actiu | Enviar correus |

### 2. Missatge d'un compte a l'altre amb l'etiqueta que toca

Amb dues sessions obertes (la meva, **fde**, i la d'**agutierrez**), envio a l'Arnau un correu amb l'assumpte **«Prova Puig»**.

Enviat el correu:

![Correu enviat](images/fase2-2-correu-enviat.png)

Al compte de l'Arnau li arriba amb l'etiqueta verda **institut**, perquè conté «Puig»:

![Correu rebut](images/fase2-2-correu-rebut.png)

### 3. Respon-hi i comprova que la resposta torna

L'Arnau respon i la resposta m'arriba a la **mateixa conversa**, amb l'etiqueta **Institut**:

![Resposta del company](images/fase2-3-resposta.png)

### 4. Original d'un missatge: SPF, DKIM i DMARC

He obert **«Mostra l'original»** de la resposta de l'Arnau (**«Re: Prova Puig»**, de agutierrez@elpuig.xeill.net).

![Original del missatge](images/fase2-4-original-missatge.png)

| Comprovació | Resultat | Què és |
|---|---|---|
| **SPF** (Sender Policy Framework) | PASS amb la IP 209.85.220.41 | Un registre DNS del domini que diu **quins servidors poden enviar correu** en el seu nom. El servidor que rep comprova si la IP de qui envia hi és. |
| **DKIM** (DomainKeys Identified Mail) | PASS amb el domini elpuig-xeill-net.20260707.gappssmtp.com | El servidor que envia **signa el correu amb una clau privada** i el que el rep comprova la signatura amb la clau pública del DNS. Així se sap que el missatge **no s'ha modificat**. |
| **DMARC** (Domain-based Message Authentication, Reporting and Conformance) | FAIL | Una política DNS que exigeix que el domini del **«De:»** coincideixi (estigui alineat) amb el que ha passat SPF o DKIM, i diu què fer si falla (`none`, `quarantine` o `reject`). |

**Per què DMARC surt FAIL si SPF i DKIM passen?** La signatura DKIM és del domini `gappssmtp.com` i no del domini del «De:» (`elpuig.xeill.net`), així que la comprovació d'alineació no passa. El correu ha arribat igualment a la safata d'entrada perquè la política DMARC del domini no mana rebutjar-lo.

### 5. Llista de proves del correu: filtres i resposta automàtica

| # | Prova | Resultat esperat | Resultat obtingut |
|---|---|---|---|
| 1 | Enviar un correu amb «puig» | Arriba al compte | Correcte |
| 2 | Comprovar l'etiqueta del correu amb «puig» | Té l'etiqueta «institut» | Correcte |
| 3 | Enviar un correu amb «publicitat» | Arriba al compte | Correcte |
| 4 | Comprovar l'etiqueta del correu amb «publicitat» | Té l'etiqueta «promocions» | Correcte |
| 5 | Mirar la safata d'entrada | El correu amb «publicitat» no hi surt | Correcte |
| 6 | Correus nous normals | Apareixen a la safata d'entrada | Correcte |
| 7 | Correu del primer professor | Està marcat com a important | Correcte |
| 8 | Revisar tots els filtres | Cada correu de prova té l'acció que toca | Correcte |
| 9 | Correu del segon professor | També està marcat com a important | Correcte |
| 10 | Escriure'm des d'un altre compte | Arriba la resposta automàtica «Estic de vacances!» | Correcte |

Proves 1 i 2: enviar un correu amb «puig» i comprovar l'etiqueta «institut».

![Proves 1 i 2](images/prova-1-2-puig-institut.png)

Prova 3: enviar un correu amb «publicitat».

![Prova 3](images/prova-3-publicitat.png)

Prova 4: comprovar l'etiqueta «promocions».

![Prova 4](images/prova-4-promocions.png)

Prova 5: comprovar que no arriba a la safata d'entrada.

![Prova 5](images/prova-5-no-arriba-entrada.png)

Proves 6 i 7: comprovar que els correus nous apareixen a la safata d'entrada i que és important.

![Proves 6 i 7](images/prova-6-7-importants.png)

Prova 8: comprovar que els filtres funcionen correctament.

![Prova 8](images/prova-8-filtres.png)

Prova 9: comprovar que també és important.

![Prova 9](images/prova-9-important.png)

Prova 10: comprovar la resposta automàtica de vacances.

![Prova 10](images/prova-10-resposta-vacances.png)

---

## Fase 3: el viatge

### 1. Ruta a Google Maps

**[Enllaç a la ruta a Google My Maps](https://www.google.com/maps/d/u/0/edit?hl=ca&mid=14dTbzp4JtJU1VpnOPKkDdDhTF3OW-KY&ll=42.58455675548532%2C4.374485464343962&z=7)**

| Dia | Data | Ruta | On es dorm |
|---|---|---|---|
| 1 | 20/12/2026 | Barcelona → **Gènova** | Gènova |
| 2 | 21/12/2026 | Visitar Gènova | Gènova |
| 3 | 22/12/2026 | Gènova → **Pisa** | Pisa |
| 4 | 23/12/2026 | Pisa → **Florència** | Florència |
| 5 | 24/12/2026 | Visitar Florència | Florència |
| 6 | 25/12/2026 | Florència → **Roma** | Roma |
| 7 | 26/12/2026 | Roma → **Barcelona** | Casa |

La ruta dura set dies i **torna al punt de sortida** (Barcelona).

![Ruta del viatge](images/fase4-3-10-ruta.jpg)

### 2. Pressupost al full de càlcul

**[Enllaç al full de càlcul](https://docs.google.com/spreadsheets/d/14zZJxqqE7Gx1QsSuKrPXbTcshYYYlBFef14WdFK-UaY/edit?gid=0#gid=0)**

El full té el pressupost de **transport, allotjament, menjar i total**, calculat amb fórmules, i una cel·la amb **IF** que diu si el viatge cap dins dels 1.500 €.

#### Explicació de la funció IF

```
=IF(B5<=1500; "Dins del pressupost"; "T'has passat")
```

`IF` té tres parts, separades per `;` (a la configuració en català el separador és el punt i coma):

1. **Condició**: `B5<=1500` → el total és menor o igual a 1.500 €?
2. **Valor si és certa**: `"Dins del pressupost"`.
3. **Valor si no ho és**: `"T'has passat"`.

Si algun preu canvia i el total passa de 1.500 €, la cel·la canvia sola a «T'has passat».

### 3. Compartir el full amb el professorat amb el permís de veure

He compartit el full amb **rusben@elpuig.xeill.net** amb el permís **Lector**: el pot veure, però no el pot modificar. L'accés general és **Restringit**: només hi poden entrar les persones afegides.

![Accés al full de càlcul](images/fase4-1-acces-full.jpg)

#### Quina diferència hi ha entre compartir amb «qualsevol que tingui l'enllaç» i amb persones concretes?

- **Qualsevol que tingui l'enllaç**: el pot obrir **qualsevol persona** que aconsegueixi l'enllaç, encara que no la coneguis (per exemple, si algú el reenvia o el publica). No saps qui l'obre i no pots treure l'accés a una persona concreta.
- **Persones concretes**: només hi poden entrar els comptes que afegeixes un per un, i han d'iniciar la sessió amb aquell compte. Pots donar a cadascun un permís diferent (Lector, Comentador o Editor) i treure'l quan vulguis.

**He triat persones concretes** perquè el pressupost és un document privat i només el necessita veure el professor. Així controlo qui hi té accés i, si l'enllaç arriba a una altra persona, no el podrà obrir.

### 4. Calendari `CALENDARI_JEREMI_DE_LA_CRUZ`

Calendari creat al compte del centre (organització elpuig.xeill.net), amb la zona horària de Madrid. El viatge comença el **20/12/2026** i acaba el **27/12/2026** amb l'arribada a Barcelona. Hi ha **un esdeveniment per dia**, amb lloc i activitats:

| Data | Esdeveniment | Lloc | Activitats |
|---|---|---|---|
| Dg. 20/12 | Dia 1: Barcelona → Gènova | Gènova, Itàlia | Arribada a Gènova, visitar el port i passejar pel centre històric |
| Dl. 21/12 | Visitar Gènova | Gènova, Itàlia | L'Aquari de Gènova, la Piazza De Ferrari i el Palau Ducal |
| Dt. 22/12 | Gènova → Pisa | Pisa, Itàlia | La Torre de Pisa i la Piazza dei Miracoli |
| Dc. 23/12 | Pisa → Florència | Florència, Itàlia | El Duomo i passejar pel centre |
| Dj. 24/12 | Visitar Florència | Florència, Itàlia | La Galeria dels Uffizi, el Ponte Vecchio i la Piazza della Signoria |
| Dv. 25/12 | Florència → Roma | Roma, Itàlia | La Fontana di Trevi i la Piazza Navona |
| Ds. 26/12 | Roma → Barcelona | Barcelona, Espanya | Tornada a Barcelona i final del viatge |

Dia 1: Barcelona - Gènova (Itàlia)

![Dia 1](images/fase3-dia1.png)

Dia 2: Visitar Gènova

![Dia 2](images/fase3-dia2.png)

Dia 3: Gènova - Pisa

![Dia 3](images/fase3-dia3.png)

Dia 4: Pisa - Florència

![Dia 4](images/fase3-dia4.png)

Dia 5: Visitar Florència

![Dia 5](images/fase3-dia5.png)

Dia 6: Florència - Roma

![Dia 6](images/fase3-dia6.png)

Dia 7: Roma - Barcelona

![Dia 7](images/fase3-dia7.png)

### 5. Prestacions: esdeveniment repetit amb final, convidat que respon i recordatori

**Esdeveniment repetit amb final i recordatori:** «Preparar viatge a Itàlia», **cada diumenge** de 18:30 a 19:30, **fins al 17/1/2027**, amb un recordatori **30 minuts abans**.

![Esdeveniment repetit i recordatori](images/fase3-5-repetit-recordatori.jpg)

**Convidat:** he convidat l'Arnau a un esdeveniment del viatge i ha respost.

Vist des del compte del convidat:

![Imatge del convidat](images/fase3-5-convidat.jpg)

Vist des del meu compte (organitzador):

![Imatge de l'organitzador](images/fase3-5-organitzador.jpg)

### 6. Llista de tasques amb les reserves i les dates límit

Llista **RESERVES_VIATGES** a Google Tasks:

| Tasca | Data límit |
|---|---|
| Reserva allotjament (nits 1-3) | 08/12/2026 |
| Reserva allotjament (nits 4-7) | 08/12/2026 |
| Reserva de transport (tren o cotxe) | 12/12/2026 |
| Reserva activitats i entrades | 14/12/2026 |
| Reserva vols d'anada i tornada | 15/12/2026 |
| Contractar l'assegurança de viatge | 17/12/2026 |

Les tasques també surten al calendari el dia de la data límit.

![Llista de tasques](images/fase3-6-tasques.jpg)

### 7. Compartir el calendari amb un company amb el permís de veure tots els detalls

He compartit el calendari amb l'Arnau amb el permís **Consultar els detalls dels esdeveniments**. Des del seu compte, `CALENDARI_JEREMI_DE_LA_CRUZ` li surt a «Altres calendaris» amb tots els esdeveniments del viatge:

![Calendari compartit](images/fase3-7-compartir-calendari.jpg)

---

## Fase 4: permisos i proves

### 1. Qui té accés al full i al calendari, i treure els permisos que no calguin

Calendari:

![Accés al calendari](images/fase4-1-acces-calendari.jpg)

Full de càlcul:

![Accés al full de càlcul](images/fase4-1-acces-full.jpg)

| Recurs | Qui hi té accés | Permís | Cal? |
|---|---|---|---|
| Full del pressupost | rusben@elpuig.xeill.net (professor) | Lector | Sí, el professor l'ha de veure |
| Full del pressupost | Accés general | Restringit | Ningú més el pot obrir |
| Calendari | agutierrez@elpuig.xeill.net (company) | Consultar els detalls dels esdeveniments | Sí, ho demana la pràctica |

He revisat els permisos i no en sobra cap: ningú més que jo pot editar el full ni el calendari.

### 2. Verificació en dues passes

A **myaccount.google.com → Seguretat → Com inicies la sessió a Google** surt **Verificació en dos passos: Activa**.

![Verificació en dues passes](images/fase4-2-verificacio-dos-passos.jpg)

### 3. Llista de proves del calendari: repetició, convidat, recordatori, tasques, permisos i ruta

| # | Tipus | Prova | Resultat esperat | Resultat obtingut |
|---|---|---|---|---|
| 1 | Repetició | Crear un esdeveniment setmanal amb data final | Apareix cada setmana i s'atura a la data final | Correcte |
| 2 | Repetició | Modificar només una ocurrència | Només canvia aquella; la resta queda igual | Correcte |
| 3 | Convidat | Convidar un company a un esdeveniment | Rep el correu d'invitació | Correcte |
| 4 | Convidat | El company respon «Sí» | La resposta apareix a l'esdeveniment | Correcte |
| 5 | Recordatori | Afegir un recordatori 10 minuts abans | Arriba la notificació a l'hora indicada | Correcte |
| 6 | Tasques | Crear una llista amb les reserves i la data límit | Surt a la llista de reserves i al calendari | Correcte |
| 7 | Tasques | Marcar una tasca com a feta | Passa a completada | Correcte |
| 8 | Permisos | Comprovar qui té accés al full i al calendari | Només hi ha les persones necessàries | Correcte |
| 9 | Permisos | Entrar amb el compte del company (permís «veure tots els detalls») | Ho pot veure, però no editar | Correcte |
| 10 | Ruta | Obrir la ruta del viatge al mapa | Surten totes les parades en l'ordre correcte | Correcte |

Prova 1: repetició.

![Prova 1](images/fase4-3-1-repeticio.jpg)

Prova 2: repetició.

![Prova 2](images/fase4-3-2-repeticio.jpg)

Prova 3: convidat.

![Prova 3](images/fase4-3-3-convidat.jpg)

Prova 4: convidat.

![Prova 4](images/fase4-3-4-convidat.jpg)

Prova 5: recordatori.

![Prova 5](images/fase4-3-5-recordatori.jpg)

Prova 6: tasques.

![Prova 6](images/fase4-3-6-tasques.jpg)

Prova 7: tasques.

![Prova 7](images/fase4-3-7-tasques.jpg)

Prova 8: permisos.

![Prova 8](images/fase4-3-8-permisos.jpg)

Prova 9: permisos.

![Prova 9](images/fase4-3-9-permisos.jpg)

Prova 10: ruta.

![Prova 10](images/fase4-3-10-ruta.jpg)

---

## Per pujar nota: itinerari en HTML a GitHub Pages

He fet una pàgina web amb l'itinerari del viatge, publicada amb GitHub Pages: ruta dia a dia, mapa, activitats, captures del calendari i reserves.

### [Obrir la pàgina del viatge a Itàlia](https://fde-cpu.github.io/RA5-Viaje/viatge.html)
