# 🦈 Guide Complet : Analyse de Trafic Wireshark

*Basé sur le module TryHackMe "Wireshark Traffic Analysis"*

## 🎯 À Propos de ce Guide

Ce guide complet vous accompagne dans l'apprentissage de l'analyse de trafic réseau avec Wireshark. Chaque section présente des **scénarios concrets** avec des **énoncés explicatifs** pour vous aider à comprendre non seulement le "comment" mais aussi le "pourquoi" de chaque technique d'analyse.

### 🔍 Ce que vous apprendrez :
- **Identifier les menaces** : Scanner réseau, attaques ARP, tunneling
- **Analyser les protocoles** : HTTP, HTTPS, FTP, DNS, DHCP, Kerberos
- **Détecter les vulnérabilités** : Log4j, authentifications faibles, exfiltration
- **Créer des contre-mesures** : Règles de pare-feu, détection d'anomalies

## 📚 Table des Matières

1. [🔍 Analyse des Scans Nmap](#nmap-scans)
2. [🕸️ ARP Poisoning & Man-in-the-Middle](#arp-poisoning)
3. [🏠 Identification d'Hôtes : DHCP, NetBIOS et Kerberos](#identification-hotes)
4. [🚇 Tunneling de Trafic : DNS et ICMP](#tunneling-trafic)
5. [📄 Analyse de Protocoles en Texte Clair : FTP](#protocoles-ftp)
6. [🌐 Analyse de Protocoles en Texte Clair : HTTP](#protocoles-http)
7. [🔐 Analyse de Protocoles Chiffrés : HTTPS](#protocoles-https)
8. [🎯 Bonus : Chasse aux Identifiants](#bonus-identifiants)
9. [🛡️ Bonus : Résultats Exploitables](#bonus-resultats)

---

<a id="nmap-scans"></a>
## 🔍 Analyse des Scans Nmap

### 📖 Énoncé du Problème
**Contexte** : Vous êtes analyste sécurité et remarquez une activité suspecte sur votre réseau. Des connexions inattendues apparaissent dans vos logs, et vous soupçonnez qu'un attaquant effectue une reconnaissance de votre infrastructure.

**Mission** : Analyser le trafic réseau pour identifier :
- Le type de scan utilisé par l'attaquant
- Les ports ciblés et leur état
- L'adresse IP source de l'attaque
- Les services potentiellement exposés

### 🎯 Objectifs d'Apprentissage
- **Comprendre les signatures** des différents types de scans Nmap
- **Différencier** TCP Connect scan, SYN scan, UDP scan
- **Identifier** les techniques de contournement de détection
- **Corréler** les paquets pour reconstituer l'activité de l'attaquant

### 🔧 Filtres Wireshark Essentiels

#### 🟢 TCP Connect Scans - Détection de Reconnaissance Active
```bash
# Identifier les tentatives de connexion complètes (3-way handshake)
tcp.flags.syn == 1 and tcp.flags.ack == 0 and tcp.window_size > 1024
```
**Explication** : Ce filtre capture les paquets SYN avec une window size élevée, caractéristique des scans Nmap TCP Connect qui établissent une connexion complète.

#### 🟡 Analyse d'un port spécifique - Focus sur un service
```bash
tcp.port == 80
```
**Usage pratique** : Concentrez-vous sur les tentatives d'accès au serveur web pour identifier si l'attaquant teste spécifiquement ce service.

#### 🔴 Messages UDP de ports fermés - Détection de scan UDP
```bash
icmp.type == 3 and icmp.code == 3
```
**Pourquoi c'est important** : Les ports UDP fermés retournent des messages ICMP "Destination Unreachable". Une série de ces messages indique un scan UDP en cours.

#### ✅ Ports UDP ouverts - Services UDP actifs
```bash
udp and !(icmp.type == 3 and icmp.code == 3)
```
**Objectif** : Identifier les services UDP réellement accessibles en excluant les ports fermés.

### 🧩 Scénario d'Analyse Pratique

**Situation** : Vous ouvrez une capture Wireshark et observez :
1. **Nombreux paquets SYN** vers différents ports d'une même IP
2. **Réponses SYN-ACK** pour certains ports (ouverts)
3. **Messages RST** pour d'autres ports (fermés)
4. **Timing régulier** entre les tentatives

**Questions à se poser** :
- L'attaquant utilise-t-il un scan agressif ou furtif ?
- Quels services sont découverts comme ouverts ?
- Y a-t-il des tentatives de connexion aux services découverts ?

### 💡 Points Clés à Retenir
- **TCP Connect Scan** : Établit une connexion complète (visible dans les logs)
- **SYN Scan** : Plus furtif, n'établit pas la connexion complète
- **UDP Scan** : Plus lent, se base sur les réponses ICMP d'erreur
- **Window Size** : Indicateur technique pour identifier les outils utilisés
- **Timing** : Les délais entre paquets révèlent la stratégie de l'attaquant

---

<a id="arp-poisoning"></a>
## 🕸️ ARP Poisoning & Man-in-the-Middle

### 📖 Énoncé du Problème
**Contexte** : Les utilisateurs de votre réseau signalent des problèmes de connectivité intermittents et des comportements étranges (redirections inattendues, avertissements de certificats). Vous soupçonnez une attaque Man-in-the-Middle via ARP poisoning.

**Mission** : Analyser le trafic réseau pour :
- Détecter l'empoisonnement des tables ARP
- Identifier l'adresse MAC de l'attaquant
- Tracer le trafic intercepté par l'attaquant
- Récupérer les données sensibles compromises

### 🧠 Comprendre l'Attaque ARP Poisoning

**Principe** : L'attaquant envoie de fausses réponses ARP pour associer son adresse MAC à l'IP de la passerelle ou d'une victime, se positionnant ainsi comme intermédiaire dans les communications.

**Conséquences** :
- Interception des mots de passe
- Modification du trafic en transit
- Accès aux données sensibles non chiffrées

### 🎯 Objectifs d'Apprentissage
- **Identifier** les signes techniques d'un ARP poisoning
- **Tracer** le flux de données interceptées
- **Extraire** les informations compromises
- **Comprendre** l'impact de cette attaque sur la sécurité

### 🔧 Filtres Wireshark Essentiels

#### 🚨 Détection d'adresses dupliquées (Signature d'ARP Poisoning)
```bash
arp.duplicate-address-detected or arp.duplicate-address-frame
```
**Explication** : Wireshark détecte automatiquement quand deux adresses MAC différentes prétendent avoir la même IP. C'est le signe distinctif d'un ARP poisoning.

#### 🎯 Requêtes ARP malveillantes par un attaquant spécifique
```bash
eth.src == 00:0c:29:e2:18:b4 and arp.opcode == 1
```
**Usage pratique** : Une fois l'adresse MAC de l'attaquant identifiée, ce filtre révèle toutes ses tentatives d'empoisonnement ARP.

#### 📡 Trafic HTTP intercepté par l'attaquant
```bash
eth.dst == 00:0c:29:e2:18:b4 and http
```
**Objectif** : Tracer tout le trafic HTTP qui transite par la machine de l'attaquant, révélant l'étendue de l'interception.

#### 🔍 Recherche de tentatives de connexion POST (identifiants)
```bash
http.host == testphp.vulnweb.com and http.request.method == "POST"
```
**Pourquoi important** : Les requêtes POST contiennent souvent des identifiants ou données sensibles que l'attaquant peut capturer.

### 🛠️ Méthodologie d'Analyse Étape par Étape

#### Étape 1 : Détection de l'Anomalie
1. **Rechercher les duplications d'adresses** avec le premier filtre
2. **Noter les adresses MAC impliquées** dans l'alerte
3. **Identifier qui est l'attaquant** (souvent l'adresse inhabituelle)

#### Étape 2 : Profiling de l'Attaquant
1. **Filtrer par l'adresse MAC de l'attaquant**
2. **Analyser les patterns d'envoi** des fausses réponses ARP
3. **Identifier les cibles** de l'empoisonnement

#### Étape 3 : Analyse du Trafic Intercepté
1. **Utiliser `tcp.stream eq X`** pour suivre des conversations complètes
2. **Rechercher les requêtes HTTP POST** avec des données sensibles
3. **Examiner les formulaires de connexion** interceptés

#### Étape 4 : Extraction des Données Compromises
1. **Décoder les données POST** pour révéler les mots de passe
2. **Analyser les cookies de session** capturés
3. **Documenter l'impact** de la compromission

### 🎮 Scénario d'Investigation Pratique

**Situation observée** :
- Wireshark signale des duplications d'adresse pour 192.168.1.1
- Deux MAC addresses revendiquent cette IP : `aa:bb:cc:dd:ee:ff` (légitime) et `00:0c:29:e2:18:b4` (suspect)
- Le trafic des utilisateurs semble passer par `00:0c:29:e2:18:b4`

**Analyse à effectuer** :
1. Confirmer que `00:0c:29:e2:18:b4` est l'attaquant
2. Tracer le trafic HTTP intercepté
3. Rechercher des connexions à des sites sensibles
4. Extraire les identifiants compromis

### 💡 Points Clés à Retenir
- **ARP Poisoning** : Exploit de la confiance du protocole ARP (pas d'authentification)
- **Position privilégiée** : L'attaquant voit tout le trafic non chiffré
- **Flux TCP** : `tcp.stream eq X` est essentiel pour reconstituer les conversations
- **Données en clair** : HTTP, FTP, Telnet révèlent directement les mots de passe
- **Impact critique** : Une seule attaque peut compromettre de nombreux comptes

### 🔬 Techniques Avancées d'Analyse
- **Timing analysis** : Corréler les requêtes ARP avec l'activité réseau
- **MAC address intelligence** : Identifier le constructeur via les 3 premiers octets
- **Session hijacking** : Analyser l'usage des cookies interceptés
- **SSL stripping** : Détecter la dégradation forcée HTTPS → HTTP

---

<a id="identification-hotes"></a>
## 🏠 Identification d'Hôtes : DHCP, NetBIOS et Kerberos

### 📖 Énoncé du Problème
**Contexte** : Votre équipe de sécurité doit cartographier l'infrastructure réseau de l'entreprise pour un audit de sécurité. Vous devez identifier tous les dispositifs connectés, leurs noms, utilisateurs associés et services actifs, sans scanner activement le réseau.

**Mission** : Utiliser l'analyse passive du trafic pour :
- Dresser l'inventaire des hôtes présents sur le réseau
- Identifier les noms d'utilisateurs et d'ordinateurs
- Mapper les relations entre IP, MAC et noms d'hôtes
- Analyser l'authentification dans un environnement Windows

### 🔍 Comprendre les Protocoles d'Identification

#### DHCP (Dynamic Host Configuration Protocol)
**Rôle** : Attribution automatique des adresses IP et révélation des noms d'hôtes
**Information exploitable** : Noms des dispositifs, adresses demandées, configuration réseau

#### NetBIOS (Network Basic Input/Output System)
**Rôle** : Résolution de noms dans les réseaux Windows
**Information exploitable** : Noms d'ordinateurs, services Windows, structure du domaine

#### Kerberos
**Rôle** : Authentification sécurisée dans les domaines Windows
**Information exploitable** : Noms d'utilisateurs, tickets d'authentification, services accédés

### 🎯 Objectifs d'Apprentissage
- **Maîtriser** l'analyse passive pour l'inventaire réseau
- **Corréler** les informations de différents protocoles
- **Comprendre** les fuites d'informations involontaires
- **Identifier** les vulnérabilités d'exposition de données

### 🔧 Filtres Wireshark Essentiels

#### 📱 Recherche par nom d'hôte DHCP - Identifier un dispositif spécifique
```bash
# Rechercher un nom d'hôte spécifique (ex: téléphone Galaxy-A30)
dhcp.option.hostname contains "Galaxy-A30"
```
**Usage pratique** : Tracer les requêtes DHCP d'un dispositif pour connaître son adresse MAC et ses tentatives de connexion.

#### 🖥️ Requêtes NetBIOS - Découverte de noms Windows
```bash
nbns.flags.opcode == 5 and nbns.name contains "LIVALJM"
```
**Explication** : Opcode 5 = requête de résolution de nom. Révèle quand un ordinateur "LIVALJM" cherche à résoudre des noms sur le réseau.

#### 🌐 Requêtes DHCP par IP - Tracer l'attribution d'une adresse
```bash
dhcp.option.requested_ip_address == 172.16.13.85
```
**Objectif** : Identifier quel dispositif demande ou utilise une adresse IP spécifique.

#### 🔐 Authentification Kerberos - Identifier les utilisateurs actifs
```bash
kerberos.CNameString contains "u5"
```
**Pourquoi important** : Révèle les noms d'utilisateurs qui s'authentifient sur le domaine Windows.

### �️ Méthodologie de Cartographie Réseau

#### Phase 1 : Collecte d'Informations DHCP
1. **Analyser les requêtes DHCP Discover** pour identifier les nouveaux dispositifs
2. **Extraire les hostnames** des options DHCP
3. **Corréler IP/MAC/Hostname** pour créer un inventaire

#### Phase 2 : Analyse NetBIOS
1. **Identifier les requêtes de résolution de noms**
2. **Mapper la topologie Windows** (noms d'ordinateurs, domaines)
3. **Détecter les services Windows** actifs

#### Phase 3 : Investigation Kerberos
1. **Extraire les noms d'utilisateurs** des tickets Kerberos
2. **Identifier les services accédés** (SPNs)
3. **Analyser les patterns d'authentification**

### 📋 Informations Extractibles et Leur Valeur

#### Données DHCP
- **Hostnames** : Révèlent le type de dispositif et souvent l'utilisateur
- **MAC Addresses** : Identification unique du matériel
- **Vendor IDs** : Type et marque des dispositifs
- **Adresses IP demandées** : Préférences de configuration

#### Données NetBIOS
- **Noms d'ordinateurs** : Souvent liés aux utilisateurs (ex: "PC-JOHN")
- **Noms de domaine** : Structure organisationnelle
- **Services Windows** : Rôles des serveurs (DC, file server, etc.)

#### Données Kerberos
- **Usernames** : Comptes utilisateurs actifs
- **SPNs (Service Principal Names)** : Services accessibles
- **Realm/Domain** : Structure d'authentification

### 🎮 Scénario d'Analyse Pratique

**Situation** : Vous analysez le trafic réseau d'une entreprise et observez :
- Requête DHCP du hostname "Galaxy-A30"
- Requêtes NetBIOS de "LIVALJM-PC"
- Authentifications Kerberos pour l'utilisateur "u5"

**Questions d'investigation** :
1. Le Galaxy-A30 est-il un dispositif autorisé ?
2. Qui utilise l'ordinateur LIVALJM-PC ?
3. L'utilisateur u5 a-t-il des permissions appropriées ?
4. Y a-t-il des corrélations entre ces événements ?

### 💡 Points Clés à Retenir
- **Analyse passive** : Collecte d'informations sans interaction active
- **DHCP leak** : Les noms d'hôtes révèlent souvent plus que prévu
- **NetBIOS verbosity** : Windows est très bavard sur les réseaux
- **Kerberos transparency** : Les noms d'utilisateurs circulent en clair
- **Corrélation temporelle** : Associer les événements dans le temps
- **OSINT potential** : Ces données alimentent la reconnaissance

### 🔍 Techniques Avancées
- **MAC Address OUI lookup** : Identifier les constructeurs
- **Hostname patterns** : Détecter les conventions de nommage
- **Time correlation** : Associer activités DHCP/NetBIOS/Kerberos
- **Behavioral analysis** : Identifier les patterns d'usage anormaux

---

<a id="tunneling-trafic"></a>
## 🚇 Tunneling de Trafic : DNS et ICMP

### 📖 Énoncé du Problème
**Contexte** : Votre système de détection d'intrusion (IDS) signale une activité réseau anormale. Le volume de trafic DNS et ICMP a considérablement augmenté, mais il ne semble pas correspondre à une utilisation normale. Vous soupçonnez qu'un attaquant utilise ces protocoles "innocents" pour dissimuler des communications malveillantes.

**Mission** : Analyser le trafic pour :
- Détecter l'utilisation abusive des protocoles DNS et ICMP
- Identifier les techniques de tunneling et d'exfiltration
- Extraire les données cachées dans le trafic légitime
- Comprendre les méthodes de contournement des contrôles de sécurité

### 🧠 Comprendre le Tunneling de Protocoles

#### Principe du Tunneling
**Concept** : Encapsuler un protocole dans un autre pour contourner les contrôles de sécurité
**Motivation attaquant** : 
- Bypasser les pare-feux qui bloquent certains ports
- Dissimuler l'activité malveillante dans du trafic "normal"
- Exfiltrer des données de manière furtive

#### DNS Tunneling
**Mécanisme** : Encoder des données dans les requêtes DNS (noms de domaine)
**Avantages pour l'attaquant** : DNS traverse presque tous les pare-feux

#### ICMP Tunneling
**Mécanisme** : Encapsuler des protocoles (SSH, HTTP) dans les paquets ICMP ping
**Avantages** : ICMP est rarement filtré, considéré comme "maintenance réseau"

### 🎯 Objectifs d'Apprentissage
- **Reconnaître** les signes techniques du tunneling
- **Analyser** les patterns anormaux dans DNS et ICMP
- **Détecter** l'exfiltration de données
- **Comprendre** les techniques de contournement avancées

### 🔧 Filtres Wireshark Essentiels

#### 🔍 Tunneling ICMP - Détection de paquets anormalement volumineux
```bash
data.len > 64 and icmp
```
**Explication** : Les pings normaux contiennent peu de données (32-64 bytes). Des paquets ICMP plus volumineux indiquent souvent un tunneling.
**Que rechercher** : SSH sur ICMP, shells inversés, transferts de fichiers

#### 🌐 Requêtes DNS suspectes - Noms de domaine trop longs
```bash
dns.qry.name.len > 15 and !mdns
```
**Logique** : Les noms de domaine normaux sont courts. Des requêtes avec des noms très longs peuvent contenir des données encodées.
**Exclusion mDNS** : Éviter les faux positifs du multicast DNS

#### 📊 Analyse de fréquence DNS - Volume anormal
```bash
dns and ip.src == 192.168.1.100
```
**Usage** : Identifier une machine générant un volume anormal de requêtes DNS (signe d'exfiltration automatisée)

#### 🔒 Détection de DNS sur ports non-standard
```bash
dns and not port 53
```
**Objectif** : Détecter le DNS tunneling utilisant des ports alternatifs pour éviter la détection

### 🕵️ Techniques de Détection Avancées

#### Analyse Statistique ICMP
1. **Taille moyenne** des paquets ICMP (normal: 32-64 bytes)
2. **Fréquence** des ping (pattern régulier = suspect)
3. **Contenu** des données ICMP (rechercher des headers de protocoles)
4. **Timing analysis** : Intervalles trop réguliers ou irréguliers

#### Analyse Comportementale DNS
1. **Longueur des requêtes** : Noms de domaine inhabituellement longs
2. **Patterns d'encodage** : Base64, hexadécimal dans les noms
3. **Fréquence** : Trop de requêtes vers le même domaine
4. **Entropie** : Noms de domaine avec haute entropie (aléatoires)

### 🎮 Scénarios d'Investigation Pratique

#### Scénario 1 : ICMP Tunneling SSH
**Observations** :
- Paquets ICMP de 100+ bytes toutes les quelques secondes
- Même source/destination IP de manière constante
- Données ICMP avec patterns non-aléatoires

**Investigation** :
```bash
# Examiner le contenu des gros paquets ICMP
data.len > 100 and icmp

# Analyser le timing
icmp and ip.src == [IP_SUSPECT]
```

#### Scénario 2 : DNS Exfiltration
**Observations** :
- Requêtes DNS vers "fg45df8h4fd.malicious-domain.com"
- Noms de sous-domaines très longs et apparemment aléatoires
- Volume élevé vers un seul domaine

**Investigation** :
```bash
# Identifier les domaines suspects
dns.qry.name contains "malicious-domain.com"

# Analyser les sous-domaines longs
dns.qry.name.len > 30
```

### 🔬 Méthodes d'Extraction de Données

#### Décodage DNS
1. **Base64 decoding** des noms de sous-domaines
2. **Hexadécimal decoding** pour les données binaires
3. **Reconstruction** des données fragmentées sur plusieurs requêtes

#### Analyse ICMP
1. **Extraction des payloads** ICMP
2. **Identification des headers** de protocoles tunnelés
3. **Reconstruction** des sessions SSH ou autres protocoles

### 💡 Points Clés à Retenir
- **Taille anormale** : Premier indicateur de tunneling (ICMP > 64 bytes, DNS names > 15 chars)
- **Fréquence suspecte** : Patterns trop réguliers ou volume anormal
- **Entropie élevée** : Données encodées dans les noms DNS
- **Contenu suspect** : Headers de protocoles dans les données ICMP
- **Persistance** : Tunneling souvent maintenu longtemps
- **Domaines suspects** : DGA (Domain Generation Algorithm) ou domaines jetables

### 🛡️ Contre-mesures et Détection
- **Deep Packet Inspection** : Analyser le contenu des protocoles
- **Behavioral Analysis** : Détecter les patterns anormaux
- **DNS Sinkholing** : Rediriger les domaines malveillants
- **ICMP Filtering** : Limiter la taille des paquets ICMP
- **Entropy Analysis** : Calculer l'entropie des requêtes DNS

### 🔍 Outils Complémentaires
- **tshark** : Analyse en ligne de commande pour l'automatisation
- **dnscat2** : Outil de démonstration du DNS tunneling
- **icmptunnel** : Démonstration du tunneling ICMP
- **Custom scripts** : Automatiser la détection de patterns suspects

---

<a id="protocoles-ftp"></a>
## 📄 Analyse de Protocoles en Texte Clair : FTP

### 🎯 Objectifs
- Analyser les connexions FTP
- Identifier les tentatives d'authentification
- Détecter les transferts de fichiers

### 🔧 Filtres Wireshark Essentiels

#### Échecs d'authentification FTP
```bash
ftp.response.code == 530
```

#### Informations sur la taille des fichiers
```bash
ftp.response.code == 213
```

#### Suivi d'une session FTP spécifique
```bash
tcp.stream eq 714
```

### 📋 Éléments à Rechercher
- **Tentatives de connexion échouées** (code 530)
- **Noms de fichiers** transférés
- **Commandes système** exécutées (chmod, etc.)
- **Tailles de fichiers** accédés

### 💡 Points Clés
- **FTP en clair** : Tous les échanges sont visibles
- **Codes de réponse** : Indicateurs d'état des opérations
- **Flux TCP** : Suivre les conversations complètes

---

<a id="protocoles-http"></a>
## 🌐 Analyse de Protocoles en Texte Clair : HTTP

### 🎯 Objectifs
- Analyser le trafic web
- Détecter les anomalies d'User-Agent
- Identifier les attaques (Log4j)

### 🔧 Filtres Wireshark Essentiels

#### Analyse des User-Agents
```bash
http.user_agent
```

#### Détection d'attaques Log4j
```bash
http.request.method == POST and ip contains "jndi"
```

### 🔍 Techniques de Détection
1. **User-Agents anormaux** : Fautes d'orthographe, versions étranges
2. **Requêtes POST suspectes** : Charges utiles malveillantes
3. **Commandes Base64** : Décodage des payloads
4. **Adresses IP malveillantes** : Format "defanged" pour la documentation

### 💡 Points Clés
- **Log4j RCE** : Injection JNDI dans les headers
- **Base64 Encoding** : Technique commune d'obfuscation
- **Format Defanged** : `1.2.3.4` devient `1[.]2[.]3[.]4`

---

<a id="protocoles-https"></a>
## 🔐 Analyse de Protocoles Chiffrés : HTTPS

### 🎯 Objectifs
- Décrypter le trafic HTTPS
- Analyser les handshakes TLS
- Extraire les données HTTP/2

### 🔧 Configuration du Déchiffrement

#### Filtrage des Client Hello
```bash
(http.request or tls.handshake.type == 1) and !(ssdp)
```

#### Configuration TLS dans Wireshark
1. **Edit → Preferences**
2. **Protocols → TLS**
3. **Ajouter le fichier de clés** (KeysLogFile.txt)

#### Filtrage HTTP/2
```bash
http2
```

### 📋 Éléments Analysables Après Déchiffrement
- **Noms de serveurs** (SNI)
- **Headers HTTP/2** (authority, etc.)
- **Contenu des pages** web
- **Flags cachés** dans les réponses

### 💡 Points Clés
- **Fichiers de clés** : Nécessaires pour le déchiffrement
- **HTTP/2** : Nouvelle version du protocole HTTP
- **Export d'objets** : Récupération de fichiers transmis

---

<a id="bonus-identifiants"></a>
## 🎯 Bonus : Chasse aux Identifiants

### 🎯 Objectifs
- Identifier les authentifications faibles
- Détecter les mots de passe vides
- Analyser les méthodes d'authentification

### 🔧 Outil Intégré Wireshark

#### Recherche Automatique d'Identifiants
```
Tools → Credentials
```

### 📋 Types d'Authentification Détectables
- **HTTP Basic Auth** : Identifiants en Base64
- **Mots de passe vides** : Tentatives sans authentification
- **Protocoles en clair** : FTP, Telnet, HTTP, etc.

### 💡 Points Clés
- **Outil intégré** : Wireshark détecte automatiquement les identifiants
- **Base64 ≠ Chiffrement** : Facilement décodable
- **Mots de passe vides** : Faille de sécurité critique

---

<a id="bonus-resultats"></a>
## 🛡️ Bonus : Résultats Exploitables

### 🎯 Objectifs
- Créer des règles de pare-feu
- Générer des actions défensives
- Automatiser les réponses

### 🔧 Génération de Règles

#### Règles de Pare-feu IPFirewall
```
Tools → Firewall ACL Rules
```

#### Exemple de Règle de Blocage IP
```bash
add deny ip from 10.121.70.151 to any 21 in
```

#### Exemple de Règle d'Autorisation MAC
```bash
add allow MAC 00:d0:59:aa:af:80 any in
```

### 📋 Types de Règles Générables
- **Blocage par IP source/destination**
- **Filtrage par port**
- **Règles basées sur MAC**
- **Protocoles spécifiques**

### 💡 Points Clés
- **Réponse automatisée** : Génération directe depuis Wireshark
- **Formats multiples** : Support de différents pare-feux
- **Action immédiate** : Blocage rapide des menaces

---

## 🚀 Conseils d'Utilisation

### 📝 Bonnes Pratiques d'Investigation
1. **Sauvegardez vos filtres** fréquemment utilisés dans un fichier de configuration
2. **Documentez vos analyses** avec des captures d'écran et notes horodatées
3. **Utilisez les couleurs** pour marquer les paquets importants selon leur criticité
4. **Exportez les objets** intéressants pour analyse approfondie hors-ligne
5. **Créez des profils** pour différents types d'investigation (malware, compliance, etc.)

### ⚡ Raccourcis Essentiels
- **Ctrl+F** : Recherche dans les paquets (texte, hex, regex)
- **Ctrl+G** : Aller à un paquet spécifique par numéro
- **Ctrl+M** : Marquer/Démarquer un paquet pour référence
- **F3** : Recherche suivante dans les résultats
- **Ctrl+Shift+F** : Recherche dans tous les champs simultanément
- **Alt+←/→** : Naviguer dans l'historique des filtres

### 🎯 Méthodologie d'Investigation Professionnelle

#### Phase 1 : Reconnaissance (5-10 minutes)
1. **Vue d'ensemble** : `Statistics → Protocol Hierarchy` pour comprendre la répartition du trafic
2. **Timeline analysis** : `Statistics → I/O Graph` pour identifier les pics d'activité
3. **Endpoints** : `Statistics → Endpoints` pour identifier les machines les plus actives

#### Phase 2 : Filtrage Progressif (15-30 minutes)
1. **Filtrage large** : Commencer par les protocoles d'intérêt (http, dns, etc.)
2. **Affinement temporal** : `frame.time >= "2023-01-01 10:00:00"` pour cibler des périodes
3. **Filtrage par criticité** : Concentrer sur les alertes et anomalies

#### Phase 3 : Analyse Détaillée (30+ minutes)
1. **Corrélation temporelle** : Associer les événements dans le temps
2. **Reconstruction de sessions** : Utiliser `tcp.stream eq X` pour suivre les conversations
3. **Extraction d'artefacts** : Sauvegarder les preuves et IOCs (Indicators of Compromise)

#### Phase 4 : Documentation et Reporting
1. **Timeline reconstruction** : Créer une chronologie des événements
2. **Impact assessment** : Évaluer l'étendue et la criticité de l'incident
3. **IOC generation** : Lister les indicateurs pour la détection future
4. **Recommendations** : Proposer des mesures correctives et préventives

### 🔍 Techniques d'Analyse Avancées

#### Analyse Comportementale
- **Baseline establishment** : Définir le trafic "normal" pour détecter les anomalies
- **Pattern recognition** : Identifier les signatures d'attaques connues
- **Temporal correlation** : Associer les événements distants dans le temps
- **Cross-protocol analysis** : Corréler DNS, HTTP, ICMP pour une vue complète

#### Forensics et Attribution
- **Artifact preservation** : Maintenir la chaîne de possession des preuves
- **Hash verification** : Garantir l'intégrité des captures
- **Metadata analysis** : Analyser les timestamps et sources
- **Geolocation** : Identifier l'origine géographique des attaques

### 🛠️ Automatisation et Scripting

#### Scripts tshark Utiles
```bash
# Extraction automatique des URLs HTTP
tshark -r capture.pcap -Y "http.request" -T fields -e http.host -e http.request.uri

# Détection automatique de DNS tunneling
tshark -r capture.pcap -Y "dns.qry.name.len > 20" -T fields -e dns.qry.name

# Analyse des User-Agents suspects
tshark -r capture.pcap -Y "http.user_agent" -T fields -e http.user_agent | sort | uniq -c
```

#### Détection Automatisée
- **Sigma rules** : Créer des règles de détection pour SIEM
- **Python scripts** : Automatiser l'analyse avec pyshark
- **Snort rules** : Générer des règles IDS/IPS
- **YARA rules** : Détecter des patterns dans les payloads

---

## 📚 Ressources Additionnelles

### 🎓 Formation Continue
- **TryHackMe Room** : [Wireshark Traffic Analysis](https://tryhackme.com/room/wiresharktrafficanalysis)
- **Documentation Wireshark** : [wireshark.org](https://www.wireshark.org/)
- **Filtres de référence** : [DisplayFilters - Wireshark](https://wiki.wireshark.org/DisplayFilters)
- **Malware Traffic Analysis** : [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/)

### 🔧 Outils Complémentaires
- **NetworkMiner** : Analyse forensique réseau graphique
- **tcpdump** : Capture en ligne de commande
- **tshark** : Version CLI de Wireshark pour l'automatisation
- **Zeek (Bro)** : Plateforme d'analyse de trafic en temps réel

### 📖 Lectures Recommandées
- **"Practical Packet Analysis"** par Chris Sanders
- **"Network Forensics"** par Sherri Davidoff
- **"The Tao of Network Security Monitoring"** par Richard Bejtlich
- **SANS FOR572** : Advanced Network Forensics and Analysis

### 🏆 Certifications Liées
- **GCFA** : GIAC Certified Forensic Analyst
- **GNFA** : GIAC Network Forensic Analyst
- **GCIH** : GIAC Certified Incident Handler
- **CISSP** : Certified Information Systems Security Professional

---

## 🎖️ Conclusion

Ce guide vous a présenté les techniques essentielles d'analyse de trafic avec Wireshark dans un contexte de cybersécurité. Chaque section combine :

- **Énoncés détaillés** pour comprendre le contexte
- **Filtres pratiques** pour l'analyse opérationnelle  
- **Méthodologies éprouvées** pour l'investigation
- **Exemples concrets** tirés de situations réelles

### 🚀 Prochaines Étapes
1. **Pratiquez** avec des captures réelles (malware-traffic-analysis.net)
2. **Automatisez** vos analyses avec des scripts tshark
3. **Partagez** vos découvertes avec la communauté
4. **Continuez** votre formation avec les ressources avancées

### 💪 Développez Vos Compétences
- Participez à des **CTF réseau** (Capture The Flag)
- Rejoignez des **communautés** de sécurité (Discord, Reddit, forums)
- Contribuez à des **projets open source** d'analyse réseau
- Créez votre propre **lab d'analyse** avec des VMs

---

*Ce guide a été créé à partir du contenu TryHackMe par ValerieTafur - Enrichi et adapté pour un usage pédagogique et professionnel avancé.*

**Version** : 2.0 - Guide Explicatif Étendu  
**Dernière mise à jour** : Septembre 2025  
**Licence** : Usage éducatif et professionnel
