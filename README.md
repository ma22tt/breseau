# Bases des réseaux — Notes de cours (Ch.1 → Ch.4)

ITSCM · 1er CYB · d'après le syllabus de M. Fenidek

---

## ⚠️ QUESTIONS POTENTIELLES À L'EXAMEN

⚠️ = précisé dans le cours. Essaie de répondre de tête, puis ouvre le corrigé.

### Chapitre 1

1. ⚠️ C'est quoi un **LAN** ? un **WAN** ? Donne un exemple de chaque. *(→ 1.2)*
2. ⚠️ Différence entre **intranet**, **extranet** et **Internet** ? Remplis le tableau « En bref » (LAN / WAN / privé / public). *(→ 1.3)*
3. ⚠️ **Classer des exemples** : on te donne une situation, tu dis LAN/MAN/WAN/PAN et intranet/extranet/Internet. *(→ 1.5, exercices)*
4. ⚠️ C'est quoi un **VPN** ? À quoi ça sert ? *(→ 1.3 et 1.5)*
5. Deux avantages et deux inconvénients d'un réseau. *(→ 1.1)*

<details><summary>Corrigé Ch.1</summary>

1. **LAN** = réseau local (pièce, bâtiment, campus) d'une entreprise ou d'un particulier, ex. le réseau de ta maison. **WAN** = réseau étendu (pays, continent, monde), service acheté à un opérateur, ex. Internet, le réseau qui relie les agences d'une banque.
2. **Intranet** = réseau privé interne au personnel (LAN, privé). **Extranet** = intranet ouvert à des extérieurs choisis (télétravailleurs, filiales, fournisseurs, clients) avec mot de passe via Internet/VPN (WAN, privé). **Internet** = réseau mondial accessible à tous (WAN, public).
3. Voir les méthodes et les 10 exercices corrigés en 1.5.
4. Réseau WAN qui relie des sites ou des personnes distants avec un accès sécurisé : les données sont **chiffrées** et voyagent à travers Internet. Alternative bon marché à la ligne dédiée.
5. ✔ partage de fichiers/ressources, données centralisées (sauvegardes, sécurité). ✘ installation et maintenance coûteuses, dépendance (panne = tout le monde bloqué).

</details>

### Chapitre 2

6. Cite les **7 couches OSI** dans l'ordre, avec l'unité (PDU) et un équipement. *(→ 2.2)*
7. Différence entre **OSI** et **TCP/IP** ? *(→ 2.3)*
8. C'est quoi l'**encapsulation** ? *(→ 2.3)*
9. Différence **TCP / UDP** + un exemple de chaque. *(→ 2.6)*
10. Décris la **poignée de main** TCP. *(→ 2.6)*
11. À quoi servent **DNS**, **DHCP** (DORA), **ARP** ? *(→ 2.4, 2.7, 2.8)*
12. Différence **hub / switch** ? *(→ 2.8)*

<details><summary>Corrigé Ch.2</summary>

6. 7 Application, 6 Présentation, 5 Session (données) · 4 Transport (segment, pare-feu, port) · 3 Réseau (paquet, routeur, IP) · 2 Liaison (trame, switch, MAC) · 1 Physique (bit, hub/câble). « Pour Le Réseau Tout Se Passe Automatiquement » (de 1 à 7).
7. OSI = modèle de référence en 7 couches (ISO). TCP/IP = modèle réellement utilisé, 4 couches : Application (fusionne 5‑6‑7), Transport, Internet, Accès réseau (fusionne 1‑2).
8. À l'envoi, chaque couche ajoute son en-tête aux données de la couche du dessus (données → segment → paquet → trame → bits). À la réception, chaque couche retire le sien.
9. TCP = connecté, fiable (accusés de réception, ordre, retransmission) → web, mail. UDP = sans connexion, rapide, sans garantie → DNS, VoIP, jeux, streaming.
10. SYN (client) → SYN‑ACK (serveur) → ACK (client) : connexion établie.
11. DNS : nom → adresse IP. DHCP : donne automatiquement IP, masque, passerelle, DNS (Discover, Offer, Request, Ack). ARP : trouve l'adresse MAC qui correspond à une IP sur le LAN.
12. Hub (couche 1) recopie tout sur tous les ports → collisions. Switch (couche 2) apprend MAC → port et n'envoie qu'au destinataire.

</details>

### Chapitre 3

13. ⚠️ C'est quoi un **signal analogique** et un **signal numérique** ? Quelle **différence** entre les deux ? *(→ 3.3, 3.6)*
14. ⚠️ C'est quoi le **multiplexage** ? Différence **TDM / FDM** ? *(→ 3.11)*
15. ⚠️ **Manchester** : principe, pourquoi on l'utilise, et coder une suite de bits. *(→ 3.7)*
16. Différence **baseband / broadband** ? *(→ 3.5)*
17. Calcul de débit : exercice de la voix humaine. *(→ 3.10)*
18. C'est quoi un **modem** ? *(→ 3.9 et 3.13)*
19. Lire un signal sinusoïdal : type, période, fréquence, amplitude. *(→ 3.13)*
20. Quelles sont les deux dégradations d'un signal ? *(→ 3.13)*

<details><summary>Corrigé Ch.3</summary>

13. **Analogique** = signal continu, amplitude qui peut prendre une **infinité de valeurs** (somme de sinusoïdes) → le bruit et l'atténuation le déforment et on ne peut pas retrouver l'original. **Numérique** = nombre **fini** de valeurs (0 et 1) → tant qu'on distingue haut et bas (seuil), le bruit ne change pas l'information et on peut régénérer le signal. **Différence clé** : infinité de valeurs et sensible au bruit vs valeurs finies et robuste.
14. Faire passer **plusieurs communications sur un seul support**. **TDM** = chacun son tour dans des tranches de temps (time slots), toute la bande. **FDM** = tous en même temps, chacun sa bande de fréquences, avec des bandes de garde. Ex. TDM : central téléphonique ; FDM : téléphone + ADSL sur la même ligne.
15. Codage biphase : **toujours une transition au milieu du bit**. IEEE : **0 = haut→bas ↓, 1 = bas→haut ↑**. Pourquoi : NRZ perd la synchronisation sur les longues suites de 0 ou de 1 ; Manchester garde le récepteur synchronisé. Utilisé par Ethernet 10 Mbit/s.
16. Baseband = un seul signal occupe toute la bande (LAN Ethernet). Broadband = la bande est découpée en canaux avec chacun sa porteuse (TV câble, ADSL).
17. 2 × 3,5 kHz → 8 kHz en pratique ; × 8 bits = 64 kbit/s ; × 2 (full duplex) = 128 kbit/s par appel.
18. MOdulateur‑DEModulateur : convertit le numérique de l'ordinateur en signal analogique modulé pour une ligne analogique (téléphonique), et inversement. Couche 1.
19. On lit T sur l'axe du temps (une oscillation complète), puis **f = 1/T**, et A = hauteur max depuis 0 (ex. T = 1,5 s → f ≈ 0,67 Hz ; A = 4 V).
20. **Atténuation** (perte d'amplitude avec la distance et la fréquence) et **bruit** (interférences, ex. ondes GSM).

</details>

### Chapitre 4

21. Dessine et compare les topologies **bus, anneau, étoile, maillée** (1 avantage + 1 inconvénient). *(→ 4.4)*
22. Combien de câbles pour un **full mesh** de n machines ? *(→ 4.4)*
23. Topologie **physique** vs **logique** ? *(→ 4.3)*
24. ⚠️ **TDMA, jeton, CSMA/CA, CSMA/CD** : principe + **avantages et inconvénients** de chacun. *(→ 4.5)*
25. **Simplex / half / full duplex** + pourquoi plus de collisions avec un switch ? *(→ 4.6)*
26. Décris le **câble coaxial** (les 4 couches). *(→ 4.7)*
27. **UTP / FTP / STP** : quelle différence ? *(→ 4.7)*
28. Câble **droit ou croisé** ? Comment les reconnaître ? C'est quoi **Auto MDI‑X** ? *(→ 4.7)*
29. ⚠️ **Fibre optique** : multimode vs monomode + **avantages et inconvénients**. *(→ 4.7)*
30. ⚠️ **CPL** : principe + **avantages et inconvénients**. *(→ 4.7)*
31. ⚠️ Décoder **100Base‑TX**. *(→ 4.8)*
32. ⚠️ Quelle est la **distance théorique maximale** d'un **1000Base‑T(X)** ? *(→ 4.8)*
33. ⚠️ **100Base‑LX** : fibre ou cuivre ? Et **1000Base‑SX** ? *(→ 4.8)*

<details><summary>Corrigé Ch.4</summary>

21. Bus : simple et pas cher / câble abîmé = tout tombe, collisions. Anneau : station en panne court-circuitée / câble coupé = panne. Étoile : facile d'ajouter une station, monitoring / équipement central = point unique de panne. Maillée : très robuste / complexe et chère.
22. **n × (n − 1) / 2** (ex. 5 machines → 10 câbles).
23. Physique = forme réelle du câblage (le QUOI). Logique = comment circulent les données (le COMMENT). Ex. hub : physiquement étoile, logiquement bus.
24. **TDMA** (GSM) : chacun son créneau de temps. ✔ aucune collision ✘ créneau perdu si la station n'a rien à dire.
    **Jeton** (Token Ring) : seul celui qui a le jeton parle. ✔ pas de collision, erreurs détectées au retour du message, bon sous fort trafic ✘ lent dans un grand réseau peu chargé.
    **CSMA/CA** (Wi‑Fi) : écouter puis réserver (RTS/CTS), ACK à la fin → **éviter** les collisions. ✔ risque de collision très réduit ✘ temps d'attente, trafic en plus.
    **CSMA/CD** (Ethernet historique, hub) : écouter, émettre, **détecter** la collision, détruire, attendre un temps aléatoire, réessayer. ✔ efficace quand le réseau est peu utilisé ✘ lent sous fort trafic, pas de priorité.
25. Simplex = un sens (radio). Half = les deux sens mais pas en même temps (talkie-walkie, hub). Full = les deux en même temps (switch). Switch : chaque port = un domaine de collision + fils d'émission et de réception séparés → zéro collision.
26. Âme (fil de cuivre central) → isolant → blindage tressé métallique (contre les interférences) → gaine de protection.
27. U = aucun blindage, F = une feuille d'aluminium autour des paires, S = blindage métallique + chaque paire blindée → protection croissante contre les interférences.
28. Droit = même ordre des fils aux deux bouts (PC ↔ switch, couches différentes). Croisé = TX et RX inversés (PC ↔ PC, switch ↔ switch, même couche). Auto MDI‑X : les cartes réseau détectent et croisent elles-mêmes → câble droit partout, le croisé est obsolète.
29. Multimode = LED, plusieurs faisceaux, distances plus courtes. Monomode = laser, un seul faisceau, très longues distances. ✔ bande passante énorme (backbones), insensible aux parasites, très longues distances, sécurité (n'émet rien de captable), légère. ✘ installation délicate (connecteurs), coût élevé jusqu'au domicile (FTTH).
30. Les données passent par le circuit électrique (autres fréquences que le 50 Hz, donc pas d'interférence). ✔ ajout rapide avec une prise existante (réseaux temporaires, stands), mobilité, mieux que le Wi‑Fi si besoin de débit, obstacles ou sécurité (les données ne sortent pas du bâtiment), boîtiers chiffrés. ✘ un adaptateur par machine, qualité dépendante du réseau électrique.
31. 100 = 100 Mbit/s · Base = baseband (un seul signal, pas de multiplexage fréquentiel) · T = paire torsadée (cuivre), X = détail de codage (pas à retenir).
32. **100 m** (c'est du cuivre en paire torsadée : 100 m entre deux nœuds, quel que soit le débit). Pas 1 000 m !
33. 100Base‑**LX** → **fibre** (L = *long wavelength*, monomode, longues distances). 1000Base‑**SX** → **fibre** multimode (S = *short wavelength*, courtes distances).

</details>

---

# Chapitre 1 — Introduction aux réseaux

## 1.1 Définition

Un réseau informatique = des **nœuds** (PC, serveurs, imprimantes, smartphones, routeurs…) reliés par des **liens** (câble cuivre, fibre, ondes radio) qui parlent les mêmes **protocoles** (règles communes, ex. TCP/IP).

But : partager des **informations** (fichiers, messages) et des **ressources** (imprimante, connexion Internet, stockage).

```
   [PC]───┐                 nœud = appareil
   [PC]───┼──[switch]──[box]───── Internet
 [impr.]──┘     lien = câble / Wi-Fi      protocole = TCP/IP
```

| Avantages | Inconvénients |
|---|---|
| Partage de fichiers et de ressources | Installation, gestion et maintenance complexes et coûteuses |
| Données centralisées : sauvegardes plus simples, pas de doublons, sécurité mieux gérée | Utilisateurs à former |
| Logiciels installés/mis à jour depuis un seul point | Dépendance : une panne réseau bloque tout le monde |
| Matériel rentabilisé (1 imprimante pour 20 personnes) | Plus le réseau est ouvert, plus la surface d'attaque est grande (vision cyber) |
| Télétravail, assistance à distance | |

Évolution vue en cours : autrefois une infra **locale, simple, fermée** → aujourd'hui une infra **complexe et accessible de partout** (cloud, mobile, télétravail).

**Schémas du cours :**

![Cours ch.1 p.5 — Réseau d'aujourd'hui : plus complexe, plus accessible](img/c1-05.jpg)

## 1.2 Classification par taille

| Type | Nom complet | Portée | Exemple concret | Qui le gère |
|---|---|---|---|---|
| PAN | Personal Area Network | quelques mètres | téléphone + AirPods + montre (Bluetooth) | toi |
| LAN | Local Area Network | pièce, bâtiment, campus | ton réseau maison, le réseau de l'ITSCM | toi / l'entreprise |
| MAN | Metropolitan Area Network | une ville | les écoles d'une commune reliées en fibre | opérateur / commune |
| WAN | Wide Area Network | pays, monde | réseau d'un opérateur (Proximus, Orange…), Internet | un opérateur |

```
 PAN ⊂ LAN ⊂ MAN ⊂ WAN
 (m)   (bâtiment) (ville) (pays/monde)
```

- Le **WAN est un service acheté à un opérateur** : téléphonie fixe (PSTN), TV + Internet en xDSL (cuivre) ou fibre, Internet mobile (4G/5G).
- **LAN ≠ WAN en débit** : dans ton LAN tu choisis ton matériel (100 Mbit/s → 10 Gbit/s) ; vers le WAN tu es limité par ton abonnement (~100 Mbit/s cuivre, ~1 Gbit/s fibre).
- Internet est **le plus grand** WAN, d'où l'expression « WAN = Internet ». Un WAN peut aussi être **privé** (ex. le réseau qui relie les agences d'une banque).
- `[AUJOURD'HUI]` le cuivre (PSTN, xDSL) est progressivement remplacé par la fibre.

**Schémas du cours :**

![Cours ch.1 p.9 — LAN](img/c1-09.jpg)

![Cours ch.1 p.11 — WAN reliant plusieurs LAN](img/c1-11.jpg)

![Cours ch.1 p.13 — Débits LAN vs WAN](img/c1-13.jpg)

## 1.3 Internet, intranet, extranet, VPN

**Même technologie (TCP/IP, pages web), seule la portée change** : qui a le droit d'entrer.

```
                     ENTREPRISE (LAN privé)
            ┌────────────────────────────────────┐
 Employé ───┼─► [ INTRANET ]  wiki, portail RH    │
            │                                    │
            │   [ EXTRANET ]  portail fournisseurs◄──── tunnel VPN chiffré ──── Partenaire
            │                                    │      (à travers Internet)   / télétravailleur
            └──────────────[pare-feu]────────────┘
                                │
                           [ INTERNET ] ◄──────────────────────────────────── N'importe qui
                          site vitrine public
```

| « En bref » (tableau du cours) | LAN | WAN | Privé | Public |
|---|:---:|:---:|:---:|:---:|
| Intranet | ✔ | | ✔ | |
| Extranet | | ✔ | ✔ | |
| Internet | | ✔ | | ✔ |

- **Internet** : réseau mondial public, « réseau de réseaux » en TCP/IP. Accès via un **FAI/ISP** qui donne une IP. Services : web (HTTP), fichiers (FTP), mail (POP3/IMAP pour lire, SMTP pour envoyer), téléphonie (VoIP).
- **Intranet** : réseau privé interne qui fonctionne comme Internet, réservé aux employés.
- **Extranet** : l'intranet ouvert à des **partenaires choisis** (fournisseurs, clients, télétravailleurs), jamais au public. Accès sécurisé par mot de passe, via Internet, en VPN.
- **VPN** : tunnel **chiffré** à travers Internet. Relie des sites ou des personnes comme s'ils étaient sur le même réseau privé. Alternative bon marché à la ligne dédiée louée.
- Vocabulaire : on parle de données **chiffrées** ou **cryptées** (les deux s'emploient). *Déchiffrer* = avec la clé ; *décrypter* = retrouver le message sans la clé.
- `[AUJOURD'HUI]` VPN d'entreprise (WireGuard, OpenVPN, IPsec), VPN grand public (NordVPN, Proton VPN…).

**Schémas du cours :**

![Cours ch.1 p.20 — En bref : intranet / extranet / Internet](img/c1-20.jpg)

![Cours ch.1 p.22 — VPN : tunnel à travers Internet](img/c1-22.jpg)

## 1.4 Bit ou octet ?

- Débits réseau en **bits/s** (b minuscule) : Mbit/s, Gbit/s. Fichiers en **octets** (o, ou B majuscule). **1 octet = 8 bits.**
- En réseau, préfixes décimaux : k = 1 000, M = 1 000 000, G = 1 000 000 000.

**Exemple résolu** — télécharger 1 Go à 100 Mbit/s :
1. 1 Go = 1 000 Mo × 8 = 8 000 Mbit
2. 8 000 ÷ 100 = **80 s**
3. Vérif : 100 Mbit/s ÷ 8 = 12,5 Mo/s → 1 000 ÷ 12,5 = 80 s ✔

## 1.5 ⚠️ FOCUS EXAMEN — savoir classer un exemple

Le prof l'a annoncé : **LAN / WAN**, **intranet / extranet / Internet**, **VPN**, et surtout **savoir dire de quel type est un exemple donné**.

### Méthode 1 — LAN, MAN, WAN ou PAN ? → regarder la ZONE COUVERTE

```
 L'exemple tient...
   ├── autour d'une personne (quelques mètres, Bluetooth) ........ PAN
   ├── dans une pièce / un bâtiment / un campus (même site) ...... LAN   (sans fil = WLAN)
   ├── dans une ville (plusieurs sites d'une même ville) ......... MAN
   └── entre villes / pays / le monde (on passe par un opérateur) . WAN   (le plus grand = Internet)
```

Indices qui trahissent un **WAN** : « plusieurs villes », « filiale », « agences », « opérateur », « abonnement », « Internet ».
Indices qui trahissent un **LAN** : « dans le bâtiment », « à la maison », « la salle de classe », « le switch », « le Wi‑Fi de la box ».

### Méthode 2 — intranet, extranet ou Internet ? → regarder QUI A LE DROIT D'ENTRER

```
 Qui peut y accéder ?
   ├── uniquement le personnel, depuis le réseau interne ......................... INTRANET  (LAN, privé)
   ├── des personnes extérieures CHOISIES, avec mot de passe, via Internet (VPN)
   │     → télétravailleurs, filiales, fournisseurs, clients, sous-traitants ..... EXTRANET  (WAN, privé)
   └── n'importe qui, sans compte particulier ..................................... INTERNET  (WAN, public)
```

**Mot-clé du cours** : l'extranet = « l'intranet étendu vers l'extérieur, mais **non accessible au public** ».

### Méthode 3 — le VPN

- **Définition (cours)** : un VPN (*Virtual Private Network*) est un **réseau WAN** qui connecte **deux ou plusieurs sites ou individus distants** avec un **accès sécurisé**. Les données sont **chiffrées** avant de voyager à travers **Internet**.
- **Pourquoi ?** C'est l'alternative bon marché à la **« ligne dédiée »** (louée à un opérateur), très coûteuse.
- **Lien avec l'extranet** : c'est par un VPN qu'on accède à l'extranet.
- Deux cas typiques :

```
 SITE À SITE                                        ACCÈS DISTANT (une personne)
 [LAN Bruxelles]═══ tunnel chiffré ═══[LAN Lyon]    [PC du télétravailleur]═══ tunnel ═══[LAN entreprise]
          (à travers Internet)                               (depuis chez lui, via Internet)
```

### Exemples résolus

| Exemple | Taille | Accès | Pourquoi |
|---|---|---|---|
| Le wiki interne où les techniciens d'une entreprise notent leurs procédures, accessible seulement dans les bureaux | **LAN** | **Intranet** | un seul site, réservé au personnel |
| Le portail où les fournisseurs d'un supermarché se connectent avec un login pour voir les commandes | **WAN** | **Extranet** | des extérieurs choisis, via Internet, avec mot de passe |
| Le site vitrine d'une pizzeria | **WAN** | **Internet** | n'importe qui peut le voir |
| Une banque relie ses agences de Bruxelles, Liège et Anvers par des tunnels chiffrés à travers Internet | **WAN** | **VPN site à site** (→ extranet) | plusieurs villes, alternative à la ligne dédiée |

### À toi (corrigé en dessous)

1. Ton téléphone relié à tes écouteurs sans fil.
2. La salle informatique de l'ITSCM.
3. Les écoles d'une même commune reliées entre elles par la fibre de la commune.
4. Ton PC à la maison qui regarde une vidéo hébergée aux États‑Unis.
5. Un portail RH où les employés consultent leurs fiches de paie, uniquement depuis le réseau de l'entreprise.
6. Un commercial en déplacement se connecte, avec login et tunnel chiffré, aux fichiers de son entreprise.
7. Un client professionnel consulte l'état de ses commandes dans l'espace privé de son grossiste.
8. Le site public d'information de la commune.
9. Un campus avec 5 bâtiments sur le même terrain, reliés par des switchs.
10. Une entreprise belge relie sa filiale de Paris sans louer de ligne dédiée. Quelle technologie ?

<details><summary>Corrigé</summary>

1. **PAN** (quelques mètres, Bluetooth).
2. **LAN** (une salle, un bâtiment).
3. **MAN** (plusieurs sites dans une même ville).
4. **WAN** → **Internet** (on traverse des pays, accès public).
5. **Intranet** (LAN, privé : seulement le personnel, depuis l'interne).
6. **Extranet** via **VPN** (accès distant). Le cours range explicitement les **télétravailleurs** dans l'extranet.
7. **Extranet** (client = partenaire extérieur choisi, accès avec mot de passe).
8. **Internet** (public).
9. **LAN** (même site = LAN de campus, même s'il y a plusieurs bâtiments). `[PIÈGE]` pas un MAN.
10. **VPN site à site** à travers Internet (réseau WAN) : l'alternative à la ligne dédiée.

</details>

---

# Chapitre 2 — Les modèles de communication

## 2.1 Normalisation

But : faire fonctionner ensemble du matériel de **constructeurs différents**. Le contraire = **propriétaire** (incompatible).

| Organisme | Ce qu'il normalise | À retenir |
|---|---|---|
| **IEEE** | couches basses (câbles, signaux, accès au support) | 802.3 Ethernet, 802.11 Wi‑Fi, 802.1Q VLAN, 802.1X authentification |
| **ISO** | les modèles de référence | le modèle **OSI** |
| IETF (hors syllabus) | les protocoles d'Internet, publiés en **RFC** | RFC 826 = ARP, RFC 792 = ICMP… |

Un **modèle de communication** se définit par : son **nombre de couches** (+ rôle de chacune) et ses **protocoles** (règles de format et de procédure des échanges).

**Schémas du cours :**

![Cours ch.2 p.4 — Modèles OSI et TCP/IP](img/c2-004.jpg)

## 2.2 Le modèle OSI — LE tableau à savoir par cœur

OSI = **Open Systems Interconnection**.

| N° | Couche | Rôle | Unité (PDU) | Identifiant | Protocoles | Équipement (exemple réel) |
|---|---|---|---|---|---|---|
| 7 | Application | interface avec l'utilisateur / ses logiciels | données | nom de domaine, URL | HTTP(S), FTP, SMTP, POP3, IMAP, DNS, DHCP | PC, serveur |
| 6 | Présentation | format : compression, chiffrement, encodage | données | — | ASCII, UTF‑8, JPEG, TLS | PC, serveur |
| 5 | Session | ouvrir / maintenir / fermer un dialogue, points de reprise | données | — | NetBIOS, RPC | PC, serveur |
| 4 | Transport | bout en bout entre 2 **processus** : découpe, ordre, fiabilité | segment (TCP) / datagramme (UDP) | **port** | TCP, UDP | pare-feu |
| 3 | Réseau | adressage logique + **routage** entre réseaux | **paquet** | **adresse IP** | IPv4, IPv6, ICMP | **routeur** (ta box) |
| 2 | Liaison de données | livrer une trame au voisin direct, détecter les erreurs (CRC) | **trame** | **adresse MAC** | Ethernet, Wi‑Fi, ARP | **switch**, point d'accès Wi‑Fi |
| 1 | Physique | bits ↔ signaux (électrique, lumière, radio) | **bit** | — | Manchester, RJ45, fibre | hub, répéteur, câble, modem |

**Mnémotechnique (1 → 7)** : « **P**our **L**e **R**éseau, **T**out **S**e **P**asse **A**utomatiquement ».

**Ma « triforce » (à compléter avec les autres couches)** :

```
   Couche              Équipement          Identifiant
   ─────────────────────────────────────────────────────
   4 Transport    <->  pare-feu       <->  PORT
   3 Réseau       <->  ROUTEUR        <->  IP
   2 Liaison      <->  SWITCH         <->  MAC
   1 Physique     <->  HUB / câble    <->  BITS (signal)
```

Protocoles et leur couche :

| Protocole | Couche | Remarque |
|---|---|---|
| HTTP / HTTPS | 7 Application | HyperText Transfer Protocol ; le S = Secure (HTTP + TLS, chiffré) |
| FTP | 7 Application | File Transfer Protocol |
| TCP | 4 Transport | **Transmission** Control Protocol |
| UDP | 4 Transport | User Datagram Protocol |
| IP | 3 Réseau | Internet Protocol |
| Ethernet | **2 + 1** | trame + MAC (2) et câble + signal (1) |
| Wi‑Fi (802.11) | **2 + 1** | trame + MAC (2) et ondes radio (1) |

**Schémas du cours :**

![Cours ch.2 p.8 — Modèle OSI et équipements (switch, routeur)](img/c2-008.jpg)

## 2.3 OSI vs TCP/IP et encapsulation

```
        OSI                 TCP/IP               Ce qui circule
 ┌──────────────────┐  ┌──────────────┐
 │ 7 Application    │  │              │   [ Données "Bonjour" ]
 │ 6 Présentation   │  │ Application  │
 │ 5 Session        │  │              │
 ├──────────────────┤  ├──────────────┤
 │ 4 Transport      │  │ Transport    │   [TCP|Bonjour]                  = SEGMENT
 ├──────────────────┤  ├──────────────┤
 │ 3 Réseau         │  │ Internet     │   [IP|TCP|Bonjour]               = PAQUET
 ├──────────────────┤  ├──────────────┤
 │ 2 Liaison        │  │ Accès réseau │   [Eth|IP|TCP|Bonjour|FCS]       = TRAME
 │ 1 Physique       │  │              │   0100 0010 0110 1111 ...        = BITS
 └──────────────────┘  └──────────────┘
   envoi : on descend et chaque couche AJOUTE son en-tête (encapsulation)
   réception : on remonte et chaque couche RETIRE son en-tête (désencapsulation)
```

- TCP/IP a 4 couches : **pas de couche session ni présentation séparées**, elles sont fusionnées dans « Application ».
- Seuls les 2 PC aux extrémités ouvrent les 7 couches. **Switch = couches 1‑2**, **routeur = couches 1‑3**.

**Schémas du cours :**

![Cours ch.2 p.7 — Encapsulation couche par couche](img/c2-007.jpg)

![Cours ch.2 p.114 — Les en-têtes : message, segment, paquet, trame](img/c2-114.jpg)

## 2.4 Couche 7 — Application

- **Client/serveur** (web, mail) : serveur toujours allumé, IP fixe ; les clients parlent au serveur, pas entre eux.
- **Pair-à-pair (P2P)** (BitTorrent) : pas de serveur, les pairs se parlent directement.
- **Processus** = programme qui tourne. Client = celui qui initie ; serveur = celui qui attend.
- **Socket** = la « porte » d'un processus = couple **(adresse IP, port)**. Une connexion = 4 nombres : IP src, port src, IP dst, port dst.

| Plage de ports | Nom |
|---|---|
| 0 – 1023 | Well Known Ports (services courants) |
| 1024 – 49151 | Registered Ports |
| 49152 – 65535 | Dynamic / Private (ports éphémères des clients) |

| Port | Transport | Protocole |
|---|---|---|
| 20 / 21 | TCP | FTP (données / contrôle) |
| 22 | TCP | SSH, SFTP |
| 23 | TCP | Telnet (en clair, à bannir) |
| 25 | TCP | SMTP (envoi de mail) |
| 53 | UDP (+TCP) | DNS |
| 67 / 68 | UDP | DHCP (serveur / client) |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |

**HTTP** — requête en texte :

```
GET /site2019/wp-content/uploads/2019/02/cropped-logo2.png HTTP/1.1   ← ligne de requête
Host: www.itscm2.be                                                   ← en-têtes
User-Agent: Mozilla/5.0
                                                                      ← ligne vide = fin
```

| Méthode | Où vont les données |
|---|---|
| GET | dans l'URL (`page.html?couleur=bleu`) |
| POST | dans le corps de la requête (formulaires) |
| HEAD | rien : seulement les en-têtes de la réponse |

| Code | Sens |
|---|---|
| 200 OK | succès |
| 301 / 302 | redirection définitive / temporaire |
| 400 Bad Request | requête mal formée |
| 404 Not Found | introuvable |
| 503 **Service Unavailable** | serveur indisponible / surchargé |

- **FTP** : 2 connexions TCP (21 = contrôle, 20 = données). Mot de passe **en clair**. **SFTP** = via SSH (port 22), chiffré.
- **SMTP** (25) **pousse** le mail entre serveurs ; HTTP **tire**.
- **DNS** : traduit nom → IP. Base **distribuée et hiérarchique** : racine « . » → TLD (`.be`, `.com`) → serveur faisant autorité. UDP 53 (TCP si réponse > 512 octets). Attaques : DDoS, man-in-the-middle, empoisonnement de cache.
- **Cookies** : HTTP est sans état, le cookie permet au serveur de te reconnaître. Session / permanent / interne / tiers. **Pixel espion** = image 1×1 invisible qui trahit l'ouverture d'un mail.

**Schémas du cours :**

![Cours ch.2 p.10 — Client / serveur](img/c2-010.jpg)

![Cours ch.2 p.11 — Pair-à-pair (P2P)](img/c2-011.jpg)

![Cours ch.2 p.13 — Socket](img/c2-013.jpg)

![Cours ch.2 p.15 — Plages de ports](img/c2-015.jpg)

![Cours ch.2 p.26 — Requête HTTP](img/c2-026.jpg)

![Cours ch.2 p.29 — Réponse HTTP](img/c2-029.jpg)

![Cours ch.2 p.40 — DNS : base distribuée et hiérarchique](img/c2-040.jpg)

## 2.5 Couches 6 et 5

- **Présentation (6)** : compression, chiffrement, traduction de caractères (ASCII, Unicode), conversion de formats numériques. Exemple clé : **TLS** → authentification du serveur, confidentialité, intégrité.
- **Session (5)** : établir / utiliser / fermer une connexion, points de reprise après panne. Ex. `NET USE` sous Windows.

## 2.6 Couche 4 — Transport

| | TCP (connecté) | UDP (non connecté) |
|---|---|---|
| Unité | segment | datagramme |
| Connexion | poignée de main en 3 temps | aucune |
| Fiabilité | accusés de réception, retransmission, ordre | aucune garantie |
| Contrôle de flux / congestion | oui | non |
| En-tête | 20 octets min | 8 octets |
| Exemples | web, mail, FTP, SSH | DNS, DHCP, VoIP, jeux, streaming direct |

Poignée de main + échange (ISN client 1000, serveur 5000) :

```
   CLIENT                                        SERVEUR
     │ ── SYN  seq=1000 ───────────────────────────► │
     │ ◄── SYN,ACK  seq=5000 ack=1001 ────────────── │
     │ ── ACK  seq=1001 ack=5001 ──────────────────► │   connexion établie
     │ ── PSH,ACK seq=1001 ack=5001 (200 octets) ──► │
     │ ◄── ACK  seq=5001 ack=1201 ────────────────── │   1001 + 200 = 1201
```

**Règle** : ack = seq reçu + nombre d'octets reçus (+1 si SYN ou FIN).
Fermeture en 4 temps : FIN → ACK → FIN → ACK.
MSS Ethernet : 1500 − 20 (IP) − 20 (TCP) = **1460 octets**.

**Schémas du cours :**

![Cours ch.2 p.57 — TCP et UDP](img/c2-057.jpg)

![Cours ch.2 p.58 — Segment TCP](img/c2-058.jpg)

![Cours ch.2 p.62 — Poignée de main SYN / SYN-ACK / ACK](img/c2-062.jpg)

## 2.7 Couche 3 — Réseau

- Adresse IP = **partie réseau + partie hôte**, coupées par le **masque** (`192.168.1.100 /24` → réseau `192.168.1`, hôte `100`).
- **Passerelle par défaut** = le routeur pour sortir de son réseau (« l'intersection vers les autres rues »).

Même réseau ou passerelle ? PC `192.168.1.10 /24`, passerelle `192.168.1.254` :

```
 vers 192.168.1.77  → même réseau (192.168.1.0) → ARP « qui a .77 ? » → envoi direct
 vers 8.8.8.8       → autre réseau             → ARP « qui a .254 ? » → envoi AU ROUTEUR
                                                  (IP dst reste 8.8.8.8, MAC dst = routeur)
```

Le routeur consulte sa **table de routage** : (1) réseau directement connecté → livre ; (2) route connue → next hop ; (3) aucune route → détruit + ICMP « Destination unreachable ». À chaque saut : **TTL − 1**, nouvelle trame, **les IP restent, les MAC changent**.

**DHCP — DORA** (UDP, client 68 / serveur 67) :

```
 Client (0.0.0.0)                          Serveur DHCP (ex. ta box)
   │ ── 1. DISCOVER  (broadcast) ───────────────► │
   │ ◄── 2. OFFER   (IP, masque, bail, GW, DNS) ── │
   │ ── 3. REQUEST  (broadcast) ────────────────► │
   │ ◄── 4. ACK ─────────────────────────────────── │
```

Pas de réponse DHCP → adresse **169.254.x.x** (APIPA) = symptôme de panne.

- **IPv4** = 32 bits (épuisé) ; **IPv6** = 128 bits, 8 groupes hexa. Abréviation : `2001:0db8:0000:85a3:0000:0000:ac1f:8001` → `2001:db8:0:85a3::ac1f:8001`. Pas compatible IPv4 → double pile ou traduction.
- **NAT** : la box remplace l'IP privée (`10/8`, `172.16/12`, `192.168/16`) par son IP publique. `[AUJOURD'HUI]` toutes les box domestiques.

**Schémas du cours :**

![Cours ch.2 p.85 — Table de routage](img/c2-085.jpg)

![Cours ch.2 p.89 — DHCP](img/c2-089.jpg)

![Cours ch.2 p.91 — IPv4 et IPv6](img/c2-091.jpg)

![Cours ch.2 p.95 — NAT](img/c2-095.jpg)

## 2.8 Couches 2 et 1

Trame **Ethernet II** :

```
┌───────────────┬─────────┬─────────┬───────────┬──────────────────┬─────────┐
│ Préambule+SFD │ MAC dst │ MAC src │ EtherType │ Données          │ FCS     │
│ 8 octets      │ 6       │ 6       │ 2         │ 46 à 1500        │ 4 (CRC) │
└───────────────┴─────────┴─────────┴───────────┴──────────────────┴─────────┘
  EtherType : 0x0800 = IPv4 · 0x0806 = ARP · 0x86DD = IPv6
  Trame (sans préambule) : 64 à 1518 octets · MTU = 1500
```

- **MAC** : 48 bits en **hexadécimal**, ex. `00:1c:42:3a:7b:01`. 3 premiers octets = **OUI** (fabricant). Broadcast = `ff:ff:ff:ff:ff:ff`.
- **ARP** : « qui a cette IP ? » en **broadcast** → réponse en **unicast**. Cache : `arp -a` / `ip neigh`.
- **Attaque ARP poisoning** : l'attaquant (sur le même LAN) annonce « l'IP du routeur, c'est ma MAC » → man-in-the-middle. Parades : contrôle des MAC sur le switch, IDS (ARPalert), 802.1X.
- **Hub** (couche 1) recopie sur tous les ports ; **switch** (couche 2) apprend une table **MAC → port** et n'envoie qu'au destinataire.
- **Couche 1** : bits → signaux (électrique, lumineux, radio). Détails au chapitre 3.

**Schémas du cours :**

![Cours ch.2 p.112 — Trame Ethernet II](img/c2-112.jpg)

![Cours ch.2 p.100 — Unicast / multicast / broadcast](img/c2-100.jpg)

![Cours ch.2 p.107 — Résolution ARP](img/c2-107.jpg)

![Cours ch.2 p.109 — Attaque ARP (empoisonnement du cache)](img/c2-109.jpg)

![Cours ch.2 p.111 — Hub / switch](img/c2-111.jpg)

---

# Chapitre 3 — Couche physique : traitement du signal

## 3.1 Deux familles de transmission

| Transmission | Support | Exemple |
|---|---|---|
| **Filaire** | signal **électrique** dans un conducteur | Ethernet (câble RJ45) |
| **Sans fil** | signal **électromagnétique** dans l'air | Wi‑Fi |

## 3.2 La sinusoïde (rappel)

```
 amplitude
    ▲      ╭──╮              ╭──╮
  A │     ╱    ╲            ╱    ╲
  0 ┼────╯──────╲──────────╯──────╲──────► temps
    │            ╲        ╱
 -A │             ╰──────╯
    │     ◄──── période T ────►
```

- **Amplitude** = hauteur de l'onde à un instant.
- **Période T** (secondes) = temps pour revenir à la même amplitude.
- **Fréquence f** (Hz) = nombre de répétitions par seconde. **f = 1 / T.**

Exemples : courant du secteur 50 Hz → T = 1/50 = 20 ms. Wi‑Fi 2,4 GHz = 2,4 milliards d'oscillations par seconde.

**Schémas du cours :**

![Cours ch.3 p.4 — Sinusoïde : amplitude, période, fréquence](img/c3-04.jpg)

## 3.3 Signal analogique

- Un signal analogique = une **somme de sinusoïdes** de fréquences et amplitudes différentes. Le **spectre** montre quelles fréquences le composent (ex. un son = plusieurs fréquences).
- Son amplitude peut prendre une **infinité de valeurs** → la moindre perturbation (**bruit**, **atténuation**) modifie le signal, et le récepteur ne peut pas savoir ce qui était l'original.
- **Bande passante (Hz)** d'un support = intervalle de fréquences qu'il transmet sans trop atténuer.
- Exemples : la voix au téléphone fixe, la radio FM, l'ancienne TV hertzienne.

**Schémas du cours :**

![Cours ch.3 p.5 — Signal analogique = somme de sinusoïdes](img/c3-05.jpg)

![Cours ch.3 p.11 — Bande passante](img/c3-11.jpg)

## 3.4 Modulation (le principe de la porteuse)

Moduler = transformer le message (signal **modulant**, basse fréquence) en une forme adaptée au support, en faisant varier une **porteuse** haute fréquence.

But : (1) pouvoir transmettre facilement ; (2) créer **plusieurs canaux** (broadband).

| Modulation analogique | Ce qui varie | Ce qui reste fixe | Exemple |
|---|---|---|---|
| **Amplitude (AM)** | amplitude de la porteuse | fréquence | radio AM (grandes ondes) |
| **Fréquence (FM)** | fréquence de la porteuse | amplitude | radio FM (87,5–108 MHz) |

En AM, la bande occupée vaut **B = 2 × Fmax** (Fmax = plus haute fréquence à transmettre).

**Schémas du cours :**

![Cours ch.3 p.12 — Modulation d'amplitude](img/c3-12.jpg)

![Cours ch.3 p.13 — Bande occupée B = 2 × Fmax](img/c3-13.jpg)

![Cours ch.3 p.15 — AM](img/c3-15.jpg)

![Cours ch.3 p.16 — FM](img/c3-16.jpg)

## 3.5 Baseband et broadband

```
 BASEBAND : 1 seul signal occupe la bande, de 0 Hz jusqu'à sa fréquence max
   0 Hz ├████████████████████████████┤ fmax
         [        1 communication      ]

 BROADBAND : la large bande est découpée en canaux, chacun avec SA porteuse
   ├──────┤├──────┤├──────┤├──────┤
   [canal1][canal2][canal3][canal4]   → des FILTRES séparent les canaux à l'arrivée
```

- **Baseband** = le signal utilise toute la capacité pour une seule communication. `[AUJOURD'HUI]` **les LAN Ethernet** (le « Base » de 10Base‑T, suite du ch.4).
- **Broadband** = plusieurs communications en parallèle sur des fréquences différentes. Plus la bande est large, plus il y a de canaux. `[AUJOURD'HUI]` TV par câble (VOO, Telenet), ADSL, Wi‑Fi.

**Schémas du cours :**

![Cours ch.3 p.17 — Baseband / broadband](img/c3-17.jpg)

## 3.6 Signal numérique

Nombre **fini** de valeurs → une suite de 0 et de 1 (discontinu).

```
 SIGNAL NUMÉRIQUE BRUITÉ                           SIGNAL RÉGÉNÉRÉ
 niveau haut = 1  ‾\/‾\‾‾/\‾      ‾/\‾‾            ‾‾‾‾‾‾‾‾‾      ‾‾‾‾
 seuil  - - - - - - - - - - - - - - - - -   ──►
 niveau bas = 0              _/\_/\__/                       _________
```

- **Atout** : tant qu'on distingue niveau haut et niveau bas (de part et d'autre d'un **seuil**), le bruit **ne change pas l'information**. On peut régénérer un signal propre → plus robuste, meilleures distances.
- **Atténuation** = perte d'amplitude. Elle augmente fortement avec la **fréquence** et la **distance** → déformation. D'où la limite de 100 m en paire torsadée (ch.4) et les répéteurs.

**Schémas du cours :**

![Cours ch.3 p.18 — Signal numérique et seuil de bruit](img/c3-18.jpg)

![Cours ch.3 p.19 — Atténuation](img/c3-19.jpg)

## 3.7 Le codage (bits → signal sur le câble)

Le **codage** transforme les bits en un signal adapté au support. L'appareil qui code/décode = **CODEC**.

**NRZ polaire** (Non-Return-to-Zero) : 0 = −A, 1 = +A.

```
 bits :  |  1  |  0  |  1  |  1  |  0  |
 +A      |‾‾‾‾‾|     |‾‾‾‾‾‾‾‾‾‾‾|     |
 -A      |     |_____|           |_____|
```

**AMI** (Alternate Mark Inversion) : 0 = pas d'impulsion (0 V), 1 = alternativement +A puis −A.

```
 bits :  |  1  |  0  |  1  |  1  |  0  |
 +A      |‾‾‾‾‾|     |     |‾‾‾‾‾|     |
  0      |     |‾‾‾‾‾|     |     |‾‾‾‾‾|
 -A      |     |     |_____|     |     |
```

**Manchester (biphase)** ⚠️ — en convention **IEEE 802.3** (celle du prof) :
- **0 = +A puis −A** → transition **descendante** au milieu du bit (haut → bas) ↓
- **1 = −A puis +A** → transition **montante** au milieu du bit (bas → haut) ↑

Moyen mnémotechnique : **« le 1 monte »** (1 ↑, 0 ↓).

**Deux conventions existent, on a le choix** :

| Convention | 0 | 1 |
|---|---|---|
| **IEEE 802.3** (celle utilisée par le prof et dans ces notes) | ↓ haut → bas | ↑ bas → haut |
| **G.E. Thomas** (celle dessinée sur le slide p.22) | ↑ bas → haut | ↓ haut → bas |

Les deux sont correctes : l'important est d'indiquer celle qu'on utilise, et de suivre l'énoncé s'il en impose une.

**Exemple résolu** — coder `0110010` (la même suite que sur le slide, pour comparer) :

```
 bits :      0       1       1       0       0       1       0
 signal : ‾‾‾|_______|‾‾‾|___|‾‾‾‾‾‾‾|___|‾‾‾|_______|‾‾‾‾‾‾‾|___
 milieu :    ↓       ↑       ↑       ↓       ↓       ↑       ↓
          (‾ = +A   _ = −A   | = transition)
```

Méthode « des points » pour dessiner :
1. Placer un point **au milieu de chaque temps bit**.
2. Sur ce point : flèche **↓ pour un 0**, **↑ pour un 1**.
3. Relier : quand deux bits **identiques** se suivent (0 0 ou 1 1), il faut une **transition supplémentaire à la frontière** entre les deux (ex. entre les deux 1 ci-dessus : le signal redescend pour pouvoir remonter). Quand deux bits **différents** se suivent, pas de transition à la frontière.

À toi : coder `10110`.

<details><summary>Corrigé</summary>

```
 bits :      1       0       1       1       0
 signal : ___|‾‾‾‾‾‾‾|_______|‾‾‾|___|‾‾‾‾‾‾‾|___
 milieu :    ↑       ↓       ↑       ↑       ↓
```

</details>

Pourquoi Manchester ? NRZ souffre sur les longues suites de 0 ou de 1 : **perte de synchronisation**, sensibilité aux parasites, moyenne non nulle (affaiblissement). Manchester a **toujours une transition** → le récepteur reste synchronisé, codage et décodage simples.

- `[HISTORIQUE]` Manchester = **Ethernet 10 Mbit/s** (10Base‑T, 10Base2…).
- `[AUJOURD'HUI]` Ethernet plus rapide utilise d'autres codages (ex. Fast Ethernet 100 Mbit/s = 4B5B + MLT‑3 → fréquence de seulement **31,25 MHz**).

**Débit binaire** (bps) = nombre de bits transférés par seconde. Le lien entre fréquence (Hz) et débit (bps) **dépend du codage**.

**Schémas du cours :**

![Cours ch.3 p.20 — NRZ polaire](img/c3-20.jpg)

![Cours ch.3 p.21 — AMI](img/c3-21.jpg)

![Cours ch.3 p.22 — Manchester (convention G.E. Thomas : 0 ↑, 1 ↓)](img/c3-22.jpg)

![Cours ch.3 p.23 — Pourquoi Manchester](img/c3-23.jpg)

![Cours ch.3 p.24 — Bande passante et débit binaire](img/c3-24.jpg)

## 3.8 Modulation numérique

On garde une porteuse analogique, mais l'information est numérique.

| Modulation | Principe |
|---|---|
| **ASK** (Amplitude-Shift Keying) | amplitude différente selon le bit |
| **FSK** (Frequency-Shift Keying) | fréquence différente selon le bit |
| **DPSK** (Differential Phase-Shift Keying) | décalage de phase (dans le temps) |
| **Mixte** | combinaison (ex. amplitude + fréquence) pour plus de débit |

```
 bits :   0        1        1        0
 ASK :  ~~~~~   ∿∿∿∿∿∿   ∿∿∿∿∿∿   ~~~~~      (petite / grande amplitude)
 FSK :  ∿  ∿  ∿  ∿∿∿∿∿∿∿∿  ∿∿∿∿∿∿∿∿  ∿  ∿  ∿  (lente / rapide)
```

**FSK quadrivalente** : 4 fréquences pour coder **2 bits à la fois** (00, 01, 10, 11) → les mêmes 6 bits passent **2 fois plus vite** qu'en FSK bivalente.
Avantage général : la modulation numérique transmet **plus d'informations pour la même bande** que l'analogique.

**Schémas du cours :**

![Cours ch.3 p.26 — Modulations numériques](img/c3-26.jpg)

![Cours ch.3 p.27 — ASK](img/c3-27.jpg)

![Cours ch.3 p.28 — FSK](img/c3-28.jpg)

![Cours ch.3 p.29 — FSK quadrivalente](img/c3-29.jpg)

![Cours ch.3 p.30 — DPSK](img/c3-30.jpg)

![Cours ch.3 p.31 — Modulation mixte](img/c3-31.jpg)

## 3.9 xDSL et le modem

**xDSL** (x Digital Subscriber Line) = haut débit sur le **cuivre téléphonique** existant, grâce à la modulation numérique + FDM.

```
  fréquence ►
  ├── POTS ──┤├──── envoi (upload) ────┤├─────────── réception (download) ───────────┤
   téléphone          petit canal                 grand canal
  (analogique)        → ADSL = Asymétrique : on reçoit plus vite qu'on envoie
```

- **POTS** = ligne fixe analogique classique. **ADSL** = Asymmetric DSL. **VDSL** = Very high speed DSL.
- `[AUJOURD'HUI]` VDSL encore courant en Belgique, mais la fibre le remplace peu à peu.

**MODEM** = **MO**dulateur / **DEM**odulateur. Il convertit les données binaires de l'ordinateur en signal modulé **analogique** pour une liaison analogique (ligne téléphonique), et inversement. Couche **1**.

```
 [PC] ──numérique──[MODEM]~~~~ signal analogique ~~~~[MODEM]──numérique── [PC]
         (RJ45)    modulation                      démodulation   (RJ45)
                          ligne téléphonique (RJ11)
```

- `[AUJOURD'HUI]` le modem est caché dans ta **box Internet**, qui regroupe : modem + routeur + switch + point d'accès Wi‑Fi + pare-feu. En fibre, ce rôle de conversion est tenu par un boîtier terminal optique.

**Schémas du cours :**

![Cours ch.3 p.34 — Fréquences xDSL](img/c3-34.jpg)

![Cours ch.3 p.36 — Le modem](img/c3-36.jpg)

## 3.10 Conversion analogique → numérique

```
 1. signal analogique   2. ÉCHANTILLONNAGE         3. QUANTIFICATION         4. CODAGE
      ╭─╮                  │ │ │ │ │ │               niveaux arrondis          chaque échantillon
     ╱   ╲   ╭╮            │ │ │ │ │ │ │             à l'un des 2ⁿ niveaux     → n bits
 ───╯     ╲─╯ ╰──    ──►   prise de mesures    ──►   (ex. 256 = 2⁸)      ──► 10110010 01101...
                           à intervalles réguliers
```

1. **Échantillonnage** : on mesure l'amplitude à intervalles réguliers. Règle : fréquence d'échantillonnage **≥ 2 × fréquence max** du signal.
2. **Quantification** : on arrondit chaque mesure à un nombre fini de niveaux. **Valence** = nombre de niveaux = **2ⁿ** (n = nombre de bits).
3. **Codage** : chaque niveau devient un nombre binaire de n bits. Résultat : signal numérique avec amplitude, temps bit, débit, période, fréquence.

**Exemple résolu (exercice du cours) — la voix humaine** (30 Hz à 3 500 Hz) :
1. Échantillonnage minimum : 2 × 3 500 = **7 kHz**. En pratique : **8 kHz** (8 000 mesures/s).
2. Chaque échantillon sur **8 bits** → 2⁸ = **256 niveaux**.
3. Débit : 8 000 × 8 = **64 kbit/s** par sens.
4. Full duplex (les deux sens) : × 2 = **128 kbit/s par appel**.
5. Un central numérique de 4 Mbit/s → **32 voies** théoriques (30 en pratique).
6. Le GSM compresse la voix à ~**13 kbit/s** au lieu de 128 (perte de qualité).

Autre exemple : CD audio = 44,1 kHz × 16 bits × 2 canaux (stéréo) = **1 411 200 bit/s ≈ 1,41 Mbit/s**.

**Schémas du cours :**

![Cours ch.3 p.38 — Conversion analogique → numérique](img/c3-38.jpg)

![Cours ch.3 p.39 — Exercice voix (1)](img/c3-39.jpg)

![Cours ch.3 p.40 — Exercice voix (2)](img/c3-40.jpg)

## 3.11 Multiplexage

Faire passer **plusieurs communications distinctes sur un seul support physique**. Le débit total est le même, il est **partagé** entre les canaux.

```
 TDM (temps)                                   FDM (fréquence)
 chacun son tour, toute la bande               tous en même temps, chacun sa bande
 temps ►                                       fréquence ▲
 [A][B][C][D][A][B][C][D][A]...                 │ ███████████ canal C
   ↑ time slot                                  │ ░░ bande de garde ░░
                                                │ ███████████ canal B
                                                │ ░░ bande de garde ░░
                                                │ ███████████ canal A
                                                └──────────────────► temps
```

| | TDM (Time Division Multiplexing) | FDM (Frequency Division Multiplexing) |
|---|---|---|
| Ce qu'on découpe | le **temps** (time slots) | la **bande de fréquences** (canaux) |
| Qui émet quand | un émetteur à la fois, toute la bande | tous en même temps, en parallèle |
| Image | feu rouge / tour de parole | voies d'une autoroute |
| Exemple du cours | central téléphonique 4 Mbit/s : trame de 125 µs, 32 voies de 3,90 µs, 1 bit = 488 ns (voies 0 et 16 = service) | téléphone + ADSL sur la même ligne ; TV câble : canaux de 8 MHz |
| `[AUJOURD'HUI]` | GSM, téléphonie numérique | TV câble, xDSL, Wi‑Fi (en version évoluée) |

FDM prévoit une **bande de garde** entre les canaux pour éviter les interférences.

**Wi‑Fi 2,4 GHz** (FDM appliqué) : **14 canaux de 22 MHz** entre 2,402 et 2,483 GHz, mais seulement **3 non superposables : 1, 6, 11**. Débit jusqu'à 54 Mbit/s (802.11g).

```
 canal :  1    2    3    4    5    6    7    8    9   10   11
        [=====1=====]          [=====6=====]          [=====11====]   ← pas de chevauchement
             [=====2=====]  ... les autres canaux se chevauchent ...
```

`[AUJOURD'HUI]` règle pratique : configure ta box sur 1, 6 ou 11 (celui que les voisins utilisent le moins).

**Schémas du cours :**

![Cours ch.3 p.42 — Multiplexage](img/c3-42.jpg)

![Cours ch.3 p.43 — TDM](img/c3-43.jpg)

![Cours ch.3 p.44 — TDM (central 4 Mbps)](img/c3-44.jpg)

![Cours ch.3 p.45 — FDM (téléphone + ADSL)](img/c3-45.jpg)

![Cours ch.3 p.46 — FDM et bandes de garde](img/c3-46.jpg)

![Cours ch.3 p.47 — TDM vs FDM](img/c3-47.jpg)

![Cours ch.3 p.48 — Canaux Wi-Fi 2,4 GHz](img/c3-48.jpg)

## 3.12 Questions d'examen probables (Ch.3)

1. **Analogique vs numérique ?** Analogique = infinité de valeurs, sensible au bruit et à l'atténuation. Numérique = valeurs finies (0/1), robuste au bruit tant qu'on distingue les niveaux, régénérable.
2. **Multiplexage ?** Plusieurs communications sur un seul support. TDM = partage du temps ; FDM = partage des fréquences (+ bandes de garde).
3. **Coder en Manchester une suite de bits** (IEEE) : 0 = ↓ (haut→bas), 1 = ↑ (bas→haut), toujours une transition au milieu.
4. **Calculer un débit** (exercice de la voix) : f_échant × nb bits (× 2 en full duplex).

## 3.13 Exercices faits en classe

### Ex.01 — Lire un signal

1. **Type** : analogique **sinusoïdal** (forme continue, une seule sinusoïde).
2. **Période** T = **1,5 s** : temps d'une oscillation complète (lu sur l'axe du temps).
3. **Fréquence** f = 1 / T = 1 / 1,5 ≈ **0,67 Hz**.
   (Si tu as plutôt lu T ≈ 1,33 s sur le graphe, alors f = 0,75 Hz : c'est la lecture de T qui décide.)
4. **Amplitude** A = **4 V** (hauteur max depuis l'axe 0, pas de crête à crête).

```
  A ▲      ╭──╮
 4V │     ╱    ╲
  0 ┼────╯──────╲──────╱──► t (s)
    │            ╲    ╱
-4V │             ╰──╯
    │◄────── T = 1,5 s ─────►
```

### Ex.02 — Dégradations du signal

Les deux dégradations vues au cours :
- **Atténuation** : le signal perd de l'amplitude avec la **distance** (et la fréquence).
- **Bruit** : des **interférences** extérieures se superposent au signal. Ex. les **ondes GSM** d'un téléphone posé près d'un câble.

Un signal **numérique** reste lisible malgré ça tant qu'on distingue haut et bas : on retrouve la suite de bits **`10110010`**.

Pour s'entraîner, la même suite dessinée en NRZ polaire et en Manchester (IEEE) :

```
 NRZ polaire (1 = +A, 0 = −A)
 bits :      1       0       1       1       0       0       1       0
 signal : ‾‾‾‾‾‾‾|_______|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|_______________|‾‾‾‾‾‾‾|_______

 Manchester IEEE (1 = ↑, 0 = ↓)
 bits :      1       0       1       1       0       0       1       0
 signal : ___|‾‾‾‾‾‾‾|_______|‾‾‾|___|‾‾‾‾‾‾‾|___|‾‾‾|_______|‾‾‾‾‾‾‾|___
 milieu :    ↑       ↓       ↑       ↑       ↓       ↓       ↑       ↓
```

### Ex.03 — Le modem

**MODEM = MOdulateur / DEModulateur.**
- Il convertit les **données binaires** de l'ordinateur en **signal modulé (analogique)**, pour passer sur une liaison analogique (ex. ligne téléphonique) : c'est la **modulation**.
- Et inversement à l'arrivée (analogique → numérique) : c'est la **démodulation**.
- Exemple d'aujourd'hui : le modem est intégré à ta box Internet.

**Schémas du cours :**

![Cours ch.3 p.4 — Sinusoïde : amplitude, période, fréquence](img/c3-04.jpg)

![Cours ch.3 p.9 — Signal analogique parasité](img/c3-09.jpg)

![Cours ch.3 p.10 — Illustration d'un bruit « pur »](img/c3-10.jpg)

![Cours ch.3 p.19 — Atténuation](img/c3-19.jpg)

![Cours ch.3 p.36 — Le modem](img/c3-36.jpg)

---

# Chapitre 4 — Les architectures réseaux

## 4.1 La carte réseau (NIC)

**NIC** = Network Interface Card : permet à l'ordinateur de communiquer. Elle a besoin d'un **pilote (driver)** et possède une **adresse MAC unique (48 bits)**.

Options :
- **PXE** (Preboot eXecution Environment) : installer un OS depuis un serveur réseau, sans rien sur le disque. `[AUJOURD'HUI]` parcs d'entreprise, écoles.
- **WOL** (Wake On LAN) : réveiller une machine en veille par le réseau. `[AUJOURD'HUI]` serveurs, homelab.
- **ROM BOOT** : démarrer un poste sans disque (« dumb station »). `[HISTORIQUE]`

Exemples : carte Intel I219 intégrée d'un ThinkPad, puce Wi‑Fi Intel AX210, adaptateur USB‑Ethernet.
Voir sa config : `ipconfig /all` (Windows) · `ip a` (Linux) · `ifconfig` (macOS).

**Schémas du cours :**

![Cours ch.4 p.2 — Carte réseau (NIC)](img/c4-02.jpg)

![Cours ch.4 p.3 — Options : PXE, WOL, ROM boot](img/c4-03.jpg)

## 4.2 Binaire et hexadécimal (rappel)

| Base | Chiffres | Où on la croise |
|---|---|---|
| 2 (binaire) | 0, 1 | bits, masques |
| 10 (décimal) | 0 → 9 | adresses IPv4 (`192.168.1.1`) |
| 16 (hexa) | 0 → 9, A → F | **adresses MAC**, IPv6, trames Wireshark |

Exemple : `0x1C` = 1 × 16 + 12 = **28** = `0001 1100`. `0xFF` = 255 = `1111 1111`. (1 chiffre hexa = 4 bits.)

## 4.3 Topologie physique vs logique

- **Topologie physique** = la forme réelle du câblage → le **QUOI**.
- **Topologie logique** = la manière dont les données circulent → le **COMMENT**.
- Exemple : un **hub** a une forme physique **en étoile**, mais logiquement c'est un **bus** (tout le monde reçoit tout).

**Schémas du cours :**

![Cours ch.4 p.7 — Topologie physique / logique](img/c4-07.jpg)

## 4.4 Les topologies

**Schémas du cours :**

![Cours ch.4 p.8 — Vue d'ensemble des topologies](img/c4-08.jpg)

### Bus

```
 [T]═══╦═══════╦═══════╦═══════╦═══[T]      T = terminateur (bouchon)
      [PC]    [PC]    [PC]    [PC]
```

- Toutes les machines sur **un seul câble**. Les 2 extrémités sont **bouchées par un terminateur** qui empêche la **réflexion du signal (écho)**.
- ✔ Un nœud en panne ne paralyse pas le réseau · ✔ simple, pas cher
- ✘ Fragile : un câble abîmé = tout le monde touché · ✘ **risque de collision élevé**
- `[HISTORIQUE]` Thicknet (10Base5), Thinnet (10Base2) en câble coaxial.
- `[AUJOURD'HUI]` le principe survit hors LAN : le **bus CAN** des voitures (avec une résistance de terminaison à chaque bout).

**Schémas du cours :**

![Cours ch.4 p.9 — Bus](img/c4-09.jpg)

![Cours ch.4 p.10 — Terminateurs du bus](img/c4-10.jpg)

### Anneau (ring)

```
      [PC]──►[PC]
       ▲        │
       │        ▼
      [PC]◄──[PC]          sens unique, chaque station RÉGÉNÈRE le signal
```

- Boucle fermée : la dernière station est reliée à la première. L'info circule **dans un seul sens**, régénérée à chaque station.
- ✔ Une station en panne peut être **court-circuitée** par les cartes réseau
- ✘ Un câble coupé = tout le réseau touché
- **Double anneau** (FDDI) : un 2e anneau en sens inverse pour la **redondance** → si un endroit casse, on repart dans l'autre sens.
- **MSAU** (Multi-Station Access Unit) = l'équivalent du hub pour l'anneau (étoile en anneau), passif : ce sont les stations qui régénèrent.
- `[HISTORIQUE]` Token Ring, FDDI en LAN. `[AUJOURD'HUI]` les anneaux restent utilisés dans les réseaux fibre d'opérateurs, pour la redondance.

**Schémas du cours :**

![Cours ch.4 p.11 — Anneau](img/c4-11.jpg)

![Cours ch.4 p.13 — Anneau (schéma)](img/c4-13.jpg)

![Cours ch.4 p.16 — MSAU](img/c4-16.jpg)

### Étoile (star)

```
          [PC]   [PC]
             \   /
   [PC] ── [SWITCH] ── [PC]
             /   \
          [PC]   [Imprimante]
```

- Chaque nœud est relié à un **équipement central** (switch) qui régénère le signal.
- ✔ Ajouter/retirer une station sans gêner les autres · ✔ trafic centralisé → **monitoring** possible
- ✘ Plus cher · ✘ **si l'équipement central tombe, tout le réseau tombe** (point unique de défaillance)
- `[AUJOURD'HUI]` **quasiment tous les LAN** : ta box + ses ports, le switch d'un bureau. Le Wi‑Fi aussi est une étoile autour du point d'accès.

**Schémas du cours :**

![Cours ch.4 p.14 — Étoile](img/c4-14.jpg)

![Cours ch.4 p.15 — Étoile (schéma)](img/c4-15.jpg)

### Étoile étendue (hiérarchique) — vu en cours

```
                    [SWITCH CŒUR]
                   /      |      \
        [switch étage 1] [switch étage 2] [switch étage 3]
          /  |  \           /  |  \          /  |  \
        PC  PC  AP        PC  PC  imp.     PC  PC  serveur
```

- Plusieurs étoiles reliées entre elles → on n'est plus limité par le nombre de ports d'un seul switch.
- `[AUJOURD'HUI]` réseau d'une école ou d'une entreprise (cœur → distribution → accès).

### Maillée (mesh)

```
 FULL MESH (5 nœuds)                 PARTIAL MESH
    A───B                              A───B
    │╲ ╱│╲                             │   │
    │ ╳ │ C                            D───C───E
    │╱ ╲│╱
    D───E   (chaque nœud relié à tous)
```

- Relier les ordinateurs entre eux, **totalement (full mesh)** ou **partiellement (partial mesh)**.
- Nombre de câbles en full mesh : **n × (n − 1) / 2**.
  - Exemple : 5 nœuds → 5 × 4 / 2 = **10 câbles**. 10 nœuds → 10 × 9 / 2 = **45 câbles**. Ça explose vite !
- ✔ Très solide : peu de risque de panne générale (plusieurs chemins)
- ✘ Difficile à mettre en place, complexité qui grandit avec le nombre d'éléments
- `[AUJOURD'HUI]` cœur d'Internet et des opérateurs (partial mesh), **Wi‑Fi mesh** à la maison (TP-Link Deco, Google Nest Wifi…). Le cours note aussi que l'**air** est un support en topologie maillée.

**Schémas du cours :**

![Cours ch.4 p.17 — Maillée, n(n−1)/2](img/c4-17.jpg)

### Hybride

- Mélange de plusieurs topologies, adapté à chaque portion du réseau.
- `[AUJOURD'HUI]` **Internet** : on dit souvent qu'il a une topologie « quelconque » (ou maillée).

**Schémas du cours :**

![Cours ch.4 p.19 — Hybride](img/c4-19.jpg)

### Résumé

| Topologie | Point fort | Point faible | Encore utilisée ? |
|---|---|---|---|
| Bus | simple, pas cher | câble fragile, collisions | non en LAN (bus CAN auto) |
| Anneau | pas de collision (jeton) | câble coupé = panne | non en LAN (fibre opérateur) |
| Étoile | facile à gérer, monitoring | équipement central = point unique | **oui, partout** |
| Étoile étendue | grande taille, hiérarchie | coût | **oui, entreprises** |
| Maillée | très robuste | complexe, coûteuse | **oui, Internet, Wi‑Fi mesh** |
| Hybride | adaptée à chaque partie | complexité | **oui, Internet** |

## 4.5 Méthodes d'accès (qui a le droit de parler ?) ⚠️

⚠️ **À étudier pour l'examen : les avantages et inconvénients de chaque méthode** (slides du cours ci-dessous).

Plusieurs stations veulent émettre en même temps → il faut des règles pour éviter les **collisions**.

### TDMA (Time Division Multiple Access)

- Le temps est découpé en **tranches (time slots)** ; chaque station émet pendant la sienne, puis attend son tour.
- ✔ Aucune collision · ✘ temps perdu si une station n'a rien à envoyer (son slot reste vide)
- `[AUJOURD'HUI]` téléphonie cellulaire (GSM, GPRS, UMTS), WiMAX, ADSL2+.

**Schémas du cours :**

![Cours ch.4 p.22 — TDMA](img/c4-22.jpg)

![Cours ch.4 p.23 — TDMA : avantage / inconvénient](img/c4-23.jpg)

### Jeton (token)

```
     ┌──►[A]──►[B]──┐
     │              ▼        ● = le jeton (« bâton de parole »)
    [D]◄────●────[C]         il tourne en permanence ; seule la station qui l'a peut émettre
```

1. La station attend le jeton et vérifie qu'il est **libre**.
2. Elle y attache son message + l'adresse du destinataire → jeton **occupé**.
3. Le message fait le tour (chaque station le régénère) jusqu'au destinataire.
4. Le destinataire le renvoie avec un **indicateur de reconnaissance** et un **indicateur de copie correcte**.
5. L'émetteur compare : identique = bien transmis → le jeton redevient libre.

- ✔ Pas de collision · ✔ le retour du message détecte les erreurs · ✔ efficace quand le trafic est **important**
- ✘ **Lent** dans un grand réseau avec peu de trafic (il faut attendre le jeton)
- `[HISTORIQUE]` Token Ring (802.5), FDDI.

**Schémas du cours :**

![Cours ch.4 p.24 — Méthode du jeton](img/c4-24.jpg)

![Cours ch.4 p.26 — Jeton : avantages / inconvénient](img/c4-26.jpg)

### CSMA/CA (Collision Avoidance) — le Wi‑Fi

Principe : **« Listen before talking »** — écouter avant de parler.
Dans l'air, on ne peut pas surveiller le support aussi bien qu'un câble → on cherche à **éviter** les collisions plutôt qu'à les détecter.

Étapes (chapitre 5) :
1. La station écoute. Canal libre → elle envoie un **RTS** (Ready To Send). Collision encore possible ici.
2. L'AP répond **CTS** (Clear To Send). Toutes les stations voisines l'entendent et se taisent → plus de collision possible.
3. Fin de l'échange : l'AP envoie un **ACK** → le canal est de nouveau libre.

**Le problème du nœud caché** :

```
   [PC A] )))))))  [ AP ]  ((((((( [PC B]
     ◄──── portée de A ────►
                  ◄──── portée de B ────►
   A et B entendent l'AP, mais PAS l'un l'autre (trop loin, ou un mur entre eux).
   → chacun croit le canal libre → ils émettent en même temps → collision au niveau de l'AP.
   Solution : le CTS de l'AP est entendu par A ET par B → B sait que le canal est réservé.
```

- ✔ Risque de collision très réduit → au final **plus fiable**, même si plus lent · ✘ temps d'attente · ✘ trafic supplémentaire (RTS, CTS, ACK)
- `[AUJOURD'HUI]` **tout le Wi‑Fi** (ton téléphone, ta box).

**Schémas du cours :**

![Cours ch.4 p.27 — CSMA/CA](img/c4-27.jpg)

![Cours ch.4 p.28 — CSMA/CA (RTS / CTS / ACK)](img/c4-28.jpg)

![Cours ch.4 p.29 — CSMA/CA : avantages / inconvénients](img/c4-29.jpg)

### CSMA/CD (Collision Detection) — l'Ethernet historique

1. La station **écoute** : si le support est libre, elle émet ; sinon elle attend un temps prédéterminé.
2. Deux stations peuvent quand même trouver la voie libre **au même moment** → les messages se mélangent : **collision**.
3. Pendant l'émission, chaque station vérifie que son signal n'est **pas modifié**. Si c'est le cas → les deux messages sont **détruits**.
4. Chaque station attend un **temps aléatoire** avant de réémettre (pour ne pas recoller au même moment).

L'idée : on **accepte** le risque de collision (un risque par câble partagé). Ce qu'on veut, c'est être **prévenu** quand il y en a une pour pouvoir **réagir** : message détruit → délai → renvoi.

- ✔ Efficace quand le réseau est **peu utilisé** · ✘ lent quand le trafic est élevé · ✘ **pas de priorité possible**
- `[HISTORIQUE]` Ethernet en bus et réseaux à **hub** (half duplex). Obsolète, mais encore utile pour comprendre les vieilles technos Ethernet. Avec des switchs en full duplex, il n'y a plus de collision : CSMA/CD ne sert quasiment plus.

**Schémas du cours :**

![Cours ch.4 p.30 — CSMA/CD](img/c4-30.jpg)

![Cours ch.4 p.31 — CSMA/CD (suite)](img/c4-31.jpg)

### Résumé

| Méthode | Idée | Collisions ? | Utilisée par | Aujourd'hui |
|---|---|---|---|---|
| TDMA | chacun son créneau de temps | non | GSM, ADSL2+ | oui (cellulaire) |
| Jeton | bâton de parole qui tourne | non | Token Ring, FDDI | non |
| CSMA/CA | écouter + réserver (RTS/CTS) | évitées | Wi‑Fi (802.11) | **oui** |
| CSMA/CD | écouter, émettre, détecter, réessayer | détectées | Ethernet bus / hub | presque plus |

## 4.6 Simplex, half duplex, full duplex

```
 SIMPLEX       A ───────────► B          un seul sens, toujours           ex. radio FM, TV
 HALF DUPLEX   A ◄─── ou ───► B          les 2 sens, mais PAS en même temps ex. talkie-walkie, HUB
 FULL DUPLEX   A ◄══════════► B          les 2 sens EN MÊME TEMPS          ex. téléphone, SWITCH
```

- **Hub** = support **partagé** → half duplex → **collisions possibles** (CSMA/CD nécessaire). Tous les ports du hub = **un seul domaine de collision**.
- **Switch** = chaque port est son propre **domaine de collision**, avec un seul PC par port. En **full duplex**, les fils d'envoi et de réception sont **séparés** → **élimination totale des collisions** (chapitre 7).
- Dans les **années 2000**, on passe du hub (half duplex) au **switch** (full duplex) : **1 domaine de collision par port**, et émission + réception **simultanées** grâce à des fils séparés (une paire pour émettre, une pour recevoir).
- `[AUJOURD'HUI]` tout est full duplex (switchs). Le Wi‑Fi reste un support partagé (half duplex dans l'air → CSMA/CA).

## 4.7 Supports de communication et débit

### Câble coaxial

But simple : **un seul fil au milieu** qui transmet l'information = **l'âme** du câble (fil de cuivre plutôt épais). Autour, de l'intérieur vers l'extérieur :

```
 ┌── gaine de protection (extérieur)
 │ ┌── blindage : tresse métallique → capte les interférences
 │ │ ┌── isolant électrique
 │ │ │ ┌── ÂME : fil de cuivre central (transporte l'information)
 ▼ ▼ ▼ ▼
 ((( ● )))
```

- `[HISTORIQUE]` en LAN : Thicknet, Thinnet. `[AUJOURD'HUI]` **télédistribution** (câble TV / Internet de VOO, Telenet).

**Schémas du cours :**

![Cours ch.4 p.33 — Câble coaxial](img/c4-33.jpg)

### Paire torsadée (twisted pair) : UTP, FTP, STP

- **4 paires = 8 fils** de cuivre, **torsadés paire par paire** : cette astuce réduit les interférences → **rapport qualité/prix imbattable**.
- ✔ Coût bas · ✘ **100 m max** entre 2 nœuds (sensible aux perturbations) · ✘ moins rapide que la fibre

Les lettres **U / F / S** = le **type de blindage** :

```
 UTP  (Unshielded)  gaine ─┐   pas de blindage : seule la torsade protège
                           (≈)(≈)(≈)(≈)
 FTP  (Foiled)      gaine ─┐ ┌─ feuille d'aluminium autour de l'ensemble
                           [(≈)(≈)(≈)(≈)]
 STP  (Shielded)    gaine ─┐ ┌─ blindage métallique global + CHAQUE paire blindée
                           [[≈][≈][≈][≈]]
                 protection contre les interférences :  UTP  <  FTP  <  STP
```

| Version | Blindage | Usage |
|---|---|---|
| **UTP** (Unshielded) | aucun, seulement la torsade | maison, bureau |
| **FTP** (Foiled) | une feuille d'aluminium autour des paires | un peu mieux, sans plus |
| **STP** (Shielded) | blindage métallique (comme le coaxial) + chaque paire blindée | milieu industriel (moteurs, interférences) |

- `[AUJOURD'HUI]` en entreprise on voit de plus en plus de câbles blindés (Cat 6a / Cat 7) ; l'UTP reste courant à la maison.

**Schémas du cours :**

![Cours ch.4 p.34 — Paire torsadée : avantages / inconvénients](img/c4-34.jpg)

![Cours ch.4 p.35 — UTP / FTP / STP](img/c4-35.jpg)

#### Catégories de câbles

| Catégorie | Débit max | Fréquence max | Utilisation |
|---|---|---|---|
| 1 | — | — | téléphonie (pas de données) |
| 2 | 4 Mbps | — | Token Ring 4 Mbps |
| 3 | 10 Mbps | 16 MHz | Ethernet 10Base‑T |
| 4 | 16 Mbps | 20 MHz | Token Ring 16 Mbps |
| 5 | 100 Mbps | 100 MHz | Fast Ethernet 100Base‑TX |
| **5e** | 1 Gbps | 100 MHz | Gigabit Ethernet (1000Base‑T) |
| **6** | 1 Gbps | 250 MHz | Gigabit sur plus longue distance |
| **6a** | 10 Gbps | 500 MHz | 10 Gigabit (10GBase‑T) |
| 7 | 10 Gbps | 600 MHz | 10 Gigabit plus longue distance (blindé, connecteur GG45 / TERA / ARJ45) |

- **Diaphonie** = une paire qui perturbe sa voisine. Cat 6 : un **séparateur** isole les 4 paires → moins de diaphonie, 2× plus de bande passante que la Cat 5. Cat 7 : entièrement blindé.
- `[AUJOURD'HUI]` Cat 5e ou Cat 6 à la maison, Cat 6a en entreprise.

**Schémas du cours :**

![Cours ch.4 p.36 — Catégories de câbles](img/c4-36.jpg)

![Cours ch.4 p.64 (annexe) — Diaphonie, Cat 5e → Cat 8](img/c4-64.jpg)

![Cours ch.4 p.65 (annexe) — Câble Cat 7](img/c4-65.jpg)

#### Connecteurs

- **RJ45** : relie les **8 brins de cuivre** (4 paires) → réseau. **RJ11** : 2 paires max → téléphone.
- Cat 7 : blindage épais, sertissage RJ45 classique difficile → connecteurs GG45, TERA, ARJ45.

**Schémas du cours :**

![Cours ch.4 p.37 — Connecteurs RJ11 / RJ45](img/c4-37.jpg)

![Cours ch.4 p.38 — Connecteurs Cat 7 / 7A](img/c4-38.jpg)

![Cours ch.4 p.39 — Sertissage d'un câble](img/c4-39.jpg)

### Câble droit / câble croisé

Chaque fil de cuivre a son rôle : **TX = transmission** (émettre), **RX = réception** (recevoir).

```
 CÂBLE DROIT  (même ordre aux 2 bouts)        CÂBLE CROISÉ  (TX et RX inversés : 1↔3, 2↔6)
 PC  TX 1 ────────── 1 TX  switch              PC  TX 1 ──╲  ╱── 1 TX  PC
     TX 2 ────────── 2 TX                          TX 2 ───╲╱─── 2 TX
     RX 3 ────────── 3 RX                          RX 3 ───╱╲─── 3 RX
     RX 6 ────────── 6 RX                          RX 6 ──╱  ╲── 6 RX
 → entre couches DIFFÉRENTES                   → entre appareils de la MÊME couche
   (PC ↔ switch, routeur ↔ switch)               (PC ↔ PC, switch ↔ switch, routeur ↔ routeur)
```

- **Le problème** : deux PC reliés en câble droit émettent tous les deux sur TX, et personne n'écoute sur RX → **conflit / collision**. Le câble croisé fait l'**inversion**.
- **Astuce pour les reconnaître** (connecteur transparent) : on compare l'ordre des couleurs des fils aux deux bouts. **Même ordre → droit**, sinon → **croisé**.
- **Auto MDI / MDI‑X** : aujourd'hui (le cours situe le changement vers 2010), les **cartes réseau** détectent le câble et **se synchronisent** seules sur TX/RX → peu importe droit ou croisé, ça marche. `[AUJOURD'HUI]` le câble croisé est **obsolète**, on utilise des câbles droits partout.
- **PoE** (Power over Ethernet) : alimenter un appareil par le câble réseau. `[AUJOURD'HUI]` caméras IP, téléphones IP, points d'accès Wi‑Fi (ex. UniFi).

**Schémas du cours :**

![Cours ch.4 p.40 — Câble droit / croisé](img/c4-40.jpg)

![Cours ch.4 p.41 — PC ↔ PC](img/c4-41.jpg)

![Cours ch.4 p.42 — Switch ↔ PC](img/c4-42.jpg)

![Cours ch.4 p.43 — Règle droit / croisé](img/c4-43.jpg)

![Cours ch.4 p.44 — Auto MDI-X](img/c4-44.jpg)

### Fibre optique ⚠️

La **lumière** va plus vite que les électrons, avec beaucoup moins de pertes → **bande passante énorme**, et elle n'est (presque) **pas sujette aux interférences**.

```
 MULTIMODE (LED)                          MONOMODE (LASER)
 ┌──────────────────────────┐             ┌──────────────────────────┐
 │ ╲╱╲╱╲╱╲╱╲╱  plusieurs     │             │ ──────────── un seul      │
 │ ╱╲╱╲╱╲╱╲╱╲  faisceaux     │             │              faisceau     │
 └──────────────────────────┘             └──────────────────────────┘
   cœur large, courtes distances             cœur fin, très longues distances
   (bâtiment, campus)                        (km, WAN)
```

⚠️ **Avantages / inconvénients à connaître** :
- ✔ bande passante très large → **backbones**
- ✔ **insensible aux parasites** → on peut la tirer le long de lignes haute tension ou de caténaires
- ✔ très longues distances (plusieurs km en WAN)
- ✔ n'émet pas d'ondes captables → **sécurité maximale**
- ✔ plus légère que le cuivre
- ✘ installation délicate, surtout les **connecteurs**
- ✘ coût et entretien élevés jusqu'au domicile (**FTTH**, Fiber To The Home)

- Câble monofibre, duofibre ou multifibre ; beaucoup de connecteurs différents.
- Routage optique : signal **Réamplifié, Remodelé, Resynchronisé (3R)**.
- `[AUJOURD'HUI]` backbones, datacenters, et de plus en plus la fibre jusqu'à la maison.

**Schémas du cours :**

![Cours ch.4 p.45 — Fibre optique : multimode / monomode](img/c4-45.jpg)

![Cours ch.4 p.46 — Câbles et connecteurs fibre](img/c4-46.jpg)

![Cours ch.4 p.47 — Fibre : avantages / inconvénients](img/c4-47.jpg)

![Cours ch.4 p.48 — Routage optique (3R)](img/c4-48.jpg)

### CPL / PLC (courant porteur en ligne) ⚠️

- Les données passent par le **circuit électrique** du bâtiment (même transformateur), vers toutes les prises.
- On utilise **d'autres fréquences** (4–21 MHz) que le courant (50 Hz) → **pas d'interférence** entre les deux.
- Débit jusqu'au Gbps selon la qualité du câblage, **200 m max**, perturbé par les alimentations à découpage (PC, TV, halogènes, néons).

```
 [box] ─RJ45─[adaptateur CPL]═══ câbles électriques des murs ═══[adaptateur CPL]─RJ45─[PC]
                 (prise salon)                                       (prise chambre)
```

⚠️ **Avantages / inconvénients à connaître** :
- ✔ **pratique et flexible** : une prise existante suffit → ajout rapide (réseaux temporaires, stands de foire)
- ✔ mobilité, et mieux que le Wi‑Fi si : besoin de plus de débit, **obstacles** (murs), **sécurité** (les données ne sortent pas du bâtiment)
- ✔ les boîtiers **chiffrent** les données : pas indéchiffrable, mais mieux que rien
- ✘ un **adaptateur par machine** à acheter
- ✘ qualité **dépendante du réseau électrique**

- `[AUJOURD'HUI]` adaptateurs CPL (devolo, TP-Link) pour amener Internet dans une pièce loin de la box.

**Schémas du cours :**

![Cours ch.4 p.49 — CPL](img/c4-49.jpg)

![Cours ch.4 p.50 — CPL dans les réseaux WAN](img/c4-50.jpg)

![Cours ch.4 p.51 — CPL : avantages / inconvénients](img/c4-51.jpg)

### Ondes électromagnétiques (wireless)

- L'**air** est un support (topologie maillée). Une onde se propage à la vitesse de la lumière mais s'atténue.
- La portée dépend de la puissance : WLAN à **100 mW → ~100 m sans obstacle**.

**Schémas du cours :**

![Cours ch.4 p.52 — Ondes électromagnétiques](img/c4-52.jpg)

## 4.8 Ethernet (IEEE 802.3) : lire un nom ⚠️

**Ethernet**, c'est une technologie qui définit la **trame Ethernet** (couche 2) mais aussi toute une **variété de câbles** (couche 1). L'histoire :
1. d'abord le **coaxial en bus** : Thicknet (10Base5) puis Thinnet (10Base2) ;
2. ensuite la **paire torsadée** avec RJ45 en **topologie étoile** (hub puis switch) ;
3. puis des versions de plus en plus rapides, en cuivre et en fibre.

### Décoder un nom : `100Base-TX`

```
    100      Base       -TX
     │        │          └── support :  T  = paire torsadée (cuivre)    → 100 m max
     │        │                         X  = détail de codage (pas à retenir)
     │        │                         F  = fibre
     │        │                         SX / LX = fibre, S = Short / L = Long wavelength
     │        │                                    (type de lumière → courte / longue distance)
     │        │                         5 / 2 = coaxial (~500 m / ~200 m)
     │        └───────────── BASEband : un seul signal sur le support,
     │                       pas de multiplexage en fréquence (pas plusieurs canaux), cf. 3.5
     └────────────────────── débit en Mbit/s (10, 100, 1000 = 1G, 10G…)
```

| Version | Débit | Support | Distance max |
|---|---|---|---|
| 10Base5 (Thicknet) | 10 Mbps | gros coaxial + transceiver « vampire » (DB‑15) | 500 m |
| 10Base2 (Thinnet) | 10 Mbps | coaxial fin + connecteurs **BNC** | ~200 m |
| 10Base‑T | 10 Mbps | cuivre (paire torsadée) | **100 m** |
| 100Base‑TX (Fast Ethernet, 802.3u) | 100 Mbps | cuivre | **100 m** |
| 100Base‑FX | 100 Mbps | fibre multimode | ~1 km |
| 1000Base‑T (Gigabit) | 1 Gbps | cuivre | **100 m** |
| 1000Base‑SX / LX | 1 Gbps | fibre multimode / monomode | ~1 km / ~5 km |
| 10GBase‑T / SX / LX / EX | 10 Gbps | cuivre / multi / mono / mono | 100 m → 50 km |

**Règle d'or** : tout ce qui finit par **T** (cuivre) = **100 m**, quel que soit le débit. Les lettres **F, S, L, E** = **fibre** = distances en km.

`[HISTORIQUE]` 10Base5 et 10Base2. `[AUJOURD'HUI]` 1000Base‑T (ton PC, ta box), 10G en entreprise et datacenter.

**Schémas du cours :**

![Cours ch.4 p.55 — Les versions d'Ethernet (802.3)](img/c4-55.jpg)

![Cours ch.4 p.56 — Thicknet 10Base5](img/c4-56.jpg)

![Cours ch.4 p.57 — Thinnet 10Base2](img/c4-57.jpg)

![Cours ch.4 p.58 — Réseaux Ethernet (UTP + RJ45)](img/c4-58.jpg)

![Cours ch.4 p.59 — Lien entre débit et distance max](img/c4-59.jpg)

## 4.9 Questions d'examen probables (Ch.4)

1. **Dessiner et comparer les topologies** (bus, anneau, étoile, maillée) avec 1 avantage + 1 inconvénient chacune.
2. **Combien de câbles pour un full mesh de n machines ?** n × (n − 1) / 2.
3. ⚠️ **Avantages / inconvénients** de TDMA, jeton, CSMA/CA, CSMA/CD.
4. **Pourquoi plus de collisions avec un switch ?** Chaque port = un domaine de collision + full duplex (fils séparés).
5. **Câble droit ou croisé ?** Même couche → croisé ; couches différentes → droit (aujourd'hui Auto MDI‑X).
6. ⚠️ **Avantages / inconvénients** de la fibre et du CPL.
7. ⚠️ **Distance théorique max d'un 1000Base‑T(X) ?** **100 m** (cuivre), pas 1 000 m !
8. ⚠️ **100Base‑LX : fibre ou cuivre ?** **Fibre** (L = longue longueur d'onde).

---

*Suite du chapitre 4 (Token Ring / FDDI, Wi‑Fi 802.11) : à compléter.*
