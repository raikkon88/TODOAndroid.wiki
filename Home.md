# Beetick

Full de requeriments de Beetick. Aquest full defineix la 1a fase del desenvolupament com a MVP (Minimum Viable Product).

## Problemàtica

Tots els usuaris de qualsevol aplicació social utilitzen com a client de missatgeria instantània aplicacions com Whatsapp, telegram, signal o google hangouts entre altres. Aquest mercat ja està molt ocupat i suplert. Parlant al llarg de la nostre existència entre companys i experimentant en carn pròpia l'ús d'aquestes aplicacions de missatgeria ens n'hem adonat que hi ha casos en què la informació que s'envia a partir d'aquests missatges és difícil de filtrar o fins i tot de processar.

Posem l'exemple de qualsevol grup de what's app que pretén realitzar un esdeveniment on tots els membres del grup estan convidats. Llavors el què acaba passant és la generació d'una llista de participants que pot acabar perduda entre els diferents temes de conversa que es generen dins del grup. Aquest fet pot generar controversia.

Posem també l'exemple del professor de classes particulars que té diferents grups de whatsapp o telegram per informar els participants d'horaris, informació referent a una sessió o bé un localització. En aquest cas aquest mateix professor ha de gestionar tots aquests grups sent objecte de informació que no li interessa entre els membres del grup (missatges que s'envien entre ells). Informació que li pot interessar filtrar o directament no rebre-la. El que més li pot interessar és controlar l'assistència.

## Definició general

Beetick és una aplicació social destinada a realitzar un control de l'assistència dels possibles esdeveniments que puguin tenir els usuaris de l'aplicació.

## Target

Beetick és una aplicació destinada a qualsevol públic que posseeixi en aquesta primera fase un dispositiu android.

### Requeriments funcionals


#### Generals

- L'aplicació ha de permetre un login ràpid mitjançant un número de telèfon i que ha de ser vinculat a un dispositiu.
- No es permet l'inici de sessió simultani en aquesta primera fase i ha de tenir obligatòriament assignat un número de telèfon.
- L'aplicació ha de tenir accés als contactes del telèfon.
- Incorpora una fotografia, un nom i altres possibles camps com a informació bàsica del perfil.

#### Esdeveniments

- L'aplicació permet generar esdeveniments.
- Permet afegir contactes del telèfon als esdeveniments generats.
- L'aplicació permet participar en esdeveniments.
- L'aplicació permet veure els esdeveniments als que estic convidat.
- S'envien push notifications als contactes del telèfon que han estat convidats a un esdeveniment.
- A un esdeveniment s'hi poden vincular més d'un grup i s'hi poden afegir contactes com a convidats.
- Un esdeveniment pot ser creat a partir d'un altre.

#### Grups

- L'aplicació permet crear grups de contactes.
- La generació de grups és com a grups compartits o privats. On un grup compartit és un grup en el que tots els membres que formen part d'aquest grup poden generar esdeveniments vinculats al grup. Mentre que un grup privat és un grup que només el que l'ha generat pot crear esdeveniments i convidar als contactes que desitgi. El creador d'un grup privat és l'únic que sap de l'existència d'aquest grup i per tant pot servir per agrupar certs esdeveniments que sempre son amb els mateixos contactes.

#### Assistència

- Un cop formes part com a usuari d'un esdeveniment tens la potestat de poder acceptar o rebutjar la teva assistència així com no contestar-la.
- Quan formes part d'un esdeveniment pots veure el llistat d'assistents o no en funció de com s'ha creat l'esdeveniment. (visibilitat pública)

#### Features

 -  Un esdeveniment pot contenir "features". Els features son blocks personalitzables que es poden afegir a un esdevniment per proporcionar informació adicional a aquest esdeveniment.

Els features no estan inclosos del tot en la primera fase, el que es pretén és anar incorporant-los un cop l'aplicació estigui en una versió beta sobre MVP.

**Possibles Features** 

- Ubicació (maps)
- Camp de text
- Preu per persona
- Repetició de l'esdeveniment (calendari)
- xat?
- Sistema de pagament rotatiu
- Repartició de despeses de l'esdeveniment
- Possibilitat d'afegir documents tals com fotografies (concepte de repositori de fotos de l'esdeveniment) o factures.
- Infinitat de features possibles...

