# 🦈 Guide Complet : Wireshark Packet Operations

*Basé sur le module TryHackMe "Wireshark: Packet Operations"*

## 🎯 À Propos de ce Guide

Ce guide approfondi vous accompagne dans la maîtrise des **opérations avancées sur les paquets** avec Wireshark. Contrairement au module "The Basics", nous nous concentrons ici sur l'**analyse statistique**, le **filtrage avancé** et l'**investigation au niveau paquet** pour détecter les menaces et anomalies.

### 🔍 Ce que vous apprendrez :
- **Statistiques Wireshark** : Vue d'ensemble du trafic et identification des anomalies
- **Filtrage avancé** : Opérateurs, fonctions et expressions complexes
- **Analyse protocolaire** : Investigation détaillée IP, TCP, UDP, HTTP, DNS
- **Techniques forensiques** : Corrélation d'événements et extraction d'artefacts

## 📚 Table des Matières

1. [📊 Statistiques : Vue d'Ensemble](#statistiques-vue-ensemble)
2. [🔬 Statistiques : Détails Protocolaires](#statistiques-protocoles)
3. [🎯 Filtrage : Principes Fondamentaux](#filtrage-principes)
4. [🔍 Filtrage : Filtres Protocolaires](#filtrage-protocoles)
5. [⚡ Filtrage Avancé](#filtrage-avance)

---

<a id="statistiques-vue-ensemble"></a>
## 📊 Statistiques : Vue d'Ensemble

### 📖 Énoncé du Problème
**Contexte** : Vous venez de recevoir une capture réseau suspecte de plusieurs heures. Avant de plonger dans l'analyse détaillée, vous devez comprendre la "big picture" : quels protocoles dominent, quelles sont les conversations principales, et y a-t-il des anomalies évidentes dans la distribution du trafic ?

**Mission** : Utiliser les outils statistiques de Wireshark pour :
- Obtenir une vue d'ensemble du trafic capturé
- Identifier les protocoles et endpoints principaux
- Détecter les patterns anormaux de communication
- Prioriser les pistes d'investigation

### 🎯 Objectifs d'Apprentissage
- **Maîtriser** les outils statistiques intégrés de Wireshark
- **Interpréter** les hiérarchies de protocoles et conversations
- **Identifier** rapidement les anomalies statistiques
- **Optimiser** le processus d'investigation initiale

### 📈 Menu Statistiques : Outils Essentiels

#### 🌐 Resolved Addresses - Cartographie DNS
**Menu** : `Statistics → Resolved Addresses`

**Utilité** : Affiche toutes les résolutions DNS présentes dans la capture, permettant d'identifier rapidement :
- Les domaines contactés par les machines du réseau
- Les serveurs DNS utilisés
- Les tentatives de résolution vers des domaines suspects

**Technique d'analyse** :
1. Rechercher des domaines **inhabituels** ou **récemment créés** (DGA)
2. Identifier les **CDNs** et services cloud utilisés
3. Détecter les domaines **typiquement malveillants** (shortened URLs, suspicious TLDs)

#### 🌳 Protocol Hierarchy - Distribution des Protocoles
**Menu** : `Statistics → Protocol Hierarchy`

**Utilité** : Vue arborescente de tous les protocoles avec pourcentages et compteurs
- **Identification rapide** des protocoles dominants
- **Détection d'anomalies** (ex: trop de ICMP, DNS inhabituel)
- **Base de filtrage** : Click-droit pour créer des filtres

**Indicateurs d'alerte** :
- **ICMP > 5%** : Possible tunneling ou reconnaissance
- **DNS > 10%** : Potentielle exfiltration DNS
- **Protocoles rares** : Tunneling ou outils d'attaque

#### 💬 Conversations - Communications Bilatérales
**Menu** : `Statistics → Conversations`

**Formats disponibles** : Ethernet, IPv4, IPv6, TCP, UDP

**Analyse stratégique** :
1. **Trier par "Bytes A→B"** : Identifier les gros transferts de données
2. **Examiner les ports** : Détecter les services non-standard
3. **Analyser la durée** : Communications persistantes = potentiels C2
4. **Géolocalisation** : Identifier les connexions vers des pays suspects

#### 🎯 Endpoints - Points de Terminaison Uniques
**Menu** : `Statistics → Endpoints`

**Fonctionnalités avancées** :
- **Name Resolution** : Résolution automatique des adresses MAC (constructeurs)
- **Geolocation** : Localisation géographique des IPs (nécessite MaxMind DB)
- **Tri par trafic** : Identifier les machines les plus actives

**Configuration Geolocation** :
```
Edit → Preferences → Name Resolution → MaxMind database directories
```

### 🔍 Méthodologie d'Analyse Statistique

#### Phase 1 : Vue d'Ensemble (5 minutes)
1. **Protocol Hierarchy** : Comprendre la répartition générale
2. **Conversations IPv4** : Identifier les flux principaux
3. **Endpoints** : Localiser les machines les plus actives

#### Phase 2 : Identification d'Anomalies (10 minutes)
1. **Rechercher les outliers** dans les statistiques
2. **Vérifier la géolocalisation** des IPs externes
3. **Analyser les résolutions DNS** suspectes

#### Phase 3 : Priorisation (5 minutes)
1. **Noter les IPs/domaines suspects** pour investigation
2. **Identifier les périodes d'activité** anormale
3. **Préparer les filtres** pour l'analyse détaillée

### 💡 Points Clés à Retenir
- **Les statistiques révèlent** les patterns cachés dans le bruit
- **La géolocalisation** aide à identifier les connexions suspectes
- **La hiérarchie protocolaire** révèle les techniques d'attaque
- **Les conversations longues** peuvent indiquer des communications C2
- **Name resolution** automatise l'identification des constructeurs

### 🎮 Exercice Pratique : Analyse d'une Capture Suspecte

**Scénario** : Une capture de 2 heures d'un poste utilisateur
**Observations attendues** :
- Trafic HTTP/HTTPS normal vers sites web
- Résolutions DNS vers domaines légitimes
- Communications internes (SMB, etc.)

**Recherche d'anomalies** :
1. `Statistics → Protocol Hierarchy` → Chercher des protocoles inhabituels
2. `Statistics → Conversations` → Identifier les gros transferts
3. `Statistics → Resolved Addresses` → Rechercher les domaines suspects

---

<a id="statistiques-protocoles"></a>
## 🔬 Statistiques : Détails Protocolaires

### 📖 Énoncé du Problème
**Contexte** : L'analyse statistique générale a révélé des anomalies dans certains protocoles. Vous devez maintenant approfondir l'investigation sur des protocoles spécifiques (IPv4/IPv6, DNS, HTTP) pour comprendre les détails des communications suspectes et identifier les indicateurs de compromission.

**Mission** : Utiliser les outils statistiques spécialisés pour :
- Analyser en détail les protocoles suspects
- Identifier les patterns d'attaque spécifiques
- Extraire les IOCs (Indicators of Compromise)
- Quantifier l'impact des activités malveillantes

### 🎯 Objectifs d'Apprentissage
- **Analyser** les statistiques protocolaires spécialisées
- **Interpréter** les métriques DNS (codes de réponse, types de requêtes)
- **Identifier** les patterns HTTP malveillants
- **Corréler** les statistiques entre protocoles

### 📊 Statistiques IPv4 et IPv6

#### 🌐 Menu IPv4/IPv6 Statistics
**Menu** : `Statistics → IPv4 Statistics` / `Statistics → IPv6 Statistics`

**Utilité pour l'investigation** :
- **Segmentation par version IP** : Identifier les protocoles par stack IP
- **Distribution des adresses** : Cartographie des réseaux internes/externes
- **Analyse temporelle** : Évolution du trafic par version IP

**Cas d'usage forensique** :
1. **Détection de tunneling IPv6** dans des réseaux IPv4-only
2. **Identification de reconnaissance** via balayage d'adresses
3. **Analyse de la répartition** interne vs externe

#### 🔍 Techniques d'Analyse IPv4/IPv6
```bash
# Exemples de découvertes typiques
- Trafic IPv6 inhabituel sur réseau IPv4 → Tunneling potentiel
- Concentration sur certaines plages IP → Scan ou exfiltration
- Pics temporels anormaux → Activité programmée/automatisée
```

### 🌐 Statistiques DNS Avancées

#### 📊 Menu DNS Statistics
**Menu** : `Statistics → DNS`

**Métriques critiques pour la sécurité** :

##### 🔴 Response Codes (Rcodes)
- **NOERROR (0)** : Résolutions normales
- **NXDOMAIN (3)** : Domaines inexistants (possible DGA)
- **REFUSED (5)** : Blocage DNS (malware tentant de contacter C2)

##### 🔵 Query Types
- **Type A** : Résolutions IPv4 (normale)
- **Type AAAA** : Résolutions IPv6 (potentiel tunneling)
- **Type TXT** : Possible exfiltration de données
- **Type MX** : Reconnaissance pour spam/phishing

##### ⚡ Service Stats
- **Request-Response Time** : Détection de DNS lent (tunneling)
- **Query Rate** : Fréquence anormale (exfiltration automatisée)

#### 🕵️ Analyse Forensique DNS

**Indicateurs de compromission DNS** :
1. **Temps de réponse > 100ms** : Possible tunneling DNS
2. **Ratio NXDOMAIN > 20%** : Activité DGA (Domain Generation Algorithm)
3. **Requêtes TXT fréquentes** : Exfiltration via DNS
4. **Pics de requêtes** : Scripts automatisés

### 🌐 Statistiques HTTP Détaillées

#### 📊 Menu HTTP Statistics
**Menu** : `Statistics → HTTP`

**Métriques de sécurité HTTP** :

##### 📈 Load Distribution
- **Répartition par host** : Identifier les domaines les plus contactés
- **Analyse des User-Agents** : Détecter les outils automatisés
- **Codes de réponse** : Identifier les erreurs et succès

##### 🔍 Request Methods
- **GET** : Navigation normale
- **POST** : Envoi de données (identifiants, uploads)
- **PUT/DELETE** : Administration/API (inhabituel pour utilisateurs)

##### ⚠️ Response Codes
- **200 OK** : Succès (normal)
- **404 Not Found** : Ressources inexistantes (reconnaissance)
- **403 Forbidden** : Tentatives d'accès non autorisé
- **500 Internal Error** : Possible exploitation de vulnérabilités

#### 🎯 Analyse Comportementale HTTP

**Patterns de compromission** :
1. **User-Agent inhabituel** : Outils d'attaque, malware
2. **Ratio POST élevé** : Exfiltration de données
3. **404 répétés** : Fuzzing/reconnaissance
4. **Hosts étrangers** : Connexions vers infrastructure malveillante

### 🔬 Méthodologie d'Investigation Protocolaire

#### Workflow DNS Investigation
1. **Statistics → DNS** → Analyser les response codes
2. **Identifier les NXDOMAIN** → Possible DGA
3. **Examiner les temps de réponse** → Détecter le tunneling
4. **Filtrer les requêtes TXT** → `dns.qry.type == 16`

#### Workflow HTTP Investigation
1. **Statistics → HTTP → Load Distribution** → Identifier les hosts suspects
2. **Analyser les User-Agents** → Détecter les outils automatisés
3. **Examiner les codes d'erreur** → Tentatives d'exploitation
4. **Corréler avec DNS** → Associer résolutions et connexions

### 💡 Points Clés à Retenir
- **DNS response time > 100ms** : Indicateur de tunneling
- **HTTP 404 en masse** : Reconnaissance/fuzzing en cours
- **NXDOMAIN > 20%** : Possible activité DGA
- **User-Agents suspects** : Outils d'attaque ou malware
- **Corrélation protocolaire** : DNS + HTTP révèlent la chaîne d'attaque

### 🎮 Scénario d'Investigation : Activité Suspecte Détectée

**Situation** : Les statistiques générales montrent :
- 15% de trafic DNS (anormalement élevé)
- Pics d'activité HTTP toutes les 10 minutes
- Temps de réponse DNS moyens à 200ms

**Investigation protocolaire** :
1. **DNS Stats** → Vérifier les response codes et query types
2. **HTTP Stats** → Analyser la load distribution et user-agents  
3. **Corrélation temporelle** → Identifier les patterns répétitifs

**Questions d'investigation** :
- Les requêtes DNS inhabituelles correspondent-elles à de l'exfiltration ?
- Les connexions HTTP utilisent-elles des User-Agents suspects ?
- Y a-t-il corrélation entre pics DNS et activité HTTP ?

---

<a id="filtrage-principes"></a>
## 🎯 Filtrage : Principes Fondamentaux

### 📖 Énoncé du Problème
**Contexte** : Vous avez maintenant une compréhension statistique de votre capture et avez identifié plusieurs pistes d'investigation. Il est temps de creuser dans les détails en filtrant précisément le trafic d'intérêt. Wireshark offre deux types de filtres distincts, et maîtriser leurs syntaxes respectives est crucial pour une analyse efficace.

**Mission** : Maîtriser les systèmes de filtrage pour :
- Distinguer capture filters vs display filters
- Créer des filtres complexes avec opérateurs logiques
- Optimiser les performances d'analyse
- Éviter les erreurs de syntaxe courantes

### 🎯 Objectifs d'Apprentissage
- **Différencier** capture filters et display filters
- **Maîtriser** la syntaxe et les opérateurs
- **Créer** des expressions logiques complexes
- **Optimiser** les performances de filtrage

### 🔄 Capture Filters vs Display Filters

#### 📥 Capture Filters - Filtrage à la Source

**Principe** : Appliqués **pendant** la capture, ils déterminent quels paquets sont stockés dans le fichier .pcap

**Avantages** :
- **Performance** : Réduit la taille du fichier de capture
- **Efficacité** : Évite la surcharge du système
- **Ciblage** : Focus immédiat sur le trafic d'intérêt

**Inconvénients** :
- **Risque de perte** : Impossible de récupérer les paquets filtrés
- **Syntaxe limitée** : Moins d'options que les display filters
- **Prédiction difficile** : Difficile d'anticiper tous les besoins

##### 🔧 Syntaxe Capture Filters
**Format** : `[Scope] [Direction] [Protocol] [Logical Operators]`

**Composants** :
- **Scope** : `host`, `net`, `port`, `portrange`
- **Direction** : `src`, `dst`, `src or dst`, `src and dst`
- **Protocol** : `ether`, `wlan`, `ip`, `ip6`, `arp`, `tcp`, `udp`

**Exemples pratiques** :
```bash
# Capturer seulement le trafic web
tcp port 80 or tcp port 443

# Capturer depuis/vers une IP spécifique
host 192.168.1.100

# Capturer un réseau spécifique
net 10.0.0.0/8

# Exclure le trafic local
not net 192.168.0.0/16
```

#### 🔍 Display Filters - Filtrage Post-Capture

**Principe** : Appliqués **après** la capture, ils déterminent quels paquets sont affichés sans modifier le fichier

**Avantages** :
- **Flexibilité** : Syntaxe riche avec 3000+ protocoles supportés
- **Sécurité** : Aucune perte de données
- **Analyse itérative** : Possibilité de modifier les filtres à volonté

**Inconvénients** :
- **Performance** : Doit traiter tout le fichier
- **Complexité** : Syntaxe plus complexe à maîtriser

##### 🔧 Syntaxe Display Filters
**Format** : `protocol.field operator value [logical_operator ...]`

**Exemple de décomposition** :
```bash
tcp.port == 80 and http.request.method == "GET"
│    │     │  │     │                      │     │
│    │     │  │     │                      │     └─ Valeur
│    │     │  │     │                      └─ Opérateur de comparaison
│    │     │  │     └─ Champ HTTP
│    │     │  └─ Valeur
│    │     └─ Opérateur de comparaison
│    └─ Champ TCP
└─ Protocole
```

### ⚖️ Opérateurs de Comparaison

#### 🔍 Opérateurs Principaux
| Opérateur | Signification | Exemple |
|-----------|---------------|---------|
| `==` | Égal à | `tcp.port == 80` |
| `!=` | Différent de | `ip.src != 192.168.1.1` |
| `>` | Supérieur à | `frame.len > 1000` |
| `<` | Inférieur à | `tcp.window_size < 1024` |
| `>=` | Supérieur ou égal | `http.response.code >= 400` |
| `<=` | Inférieur ou égal | `dns.time <= 0.1` |

#### 🔤 Opérateurs de Correspondance
| Opérateur | Utilisation | Exemple |
|-----------|-------------|---------|
| `contains` | Contient la chaîne | `http.host contains "google"` |
| `matches` | Expression régulière | `http.user_agent matches "bot\|crawler"` |
| `in` | Dans un ensemble | `tcp.port in {80 443 8080}` |

#### 🔄 Opérateurs de Fonction
| Fonction | Description | Exemple |
|----------|-------------|---------|
| `upper()` | Conversion majuscules | `upper(http.host) contains "EVIL"` |
| `lower()` | Conversion minuscules | `lower(dns.qry.name) contains "malware"` |
| `string()` | Conversion en chaîne | `string(ip.addr) matches "^192\.168\."` |

### 🔗 Opérateurs Logiques

#### 🧩 Combinaisons Logiques
| Opérateur | Symbole Alternatif | Exemple |
|-----------|-------------------|---------|
| `and` | `&&` | `tcp.port == 80 and ip.src == 192.168.1.1` |
| `or` | `\|\|` | `tcp.port == 80 or tcp.port == 443` |
| `not` | `!` | `not arp and not icmp` |

#### 🎯 Groupement et Priorité
```bash
# Utiliser des parenthèses pour clarifier la logique
(tcp.port == 80 or tcp.port == 443) and ip.src == 192.168.1.100

# Éviter les ambiguïtés
tcp.port == 80 or tcp.port == 443 and ip.src == 192.168.1.100  # INCORRECT !
```

### 🎨 Interface de Filtrage

#### 🎨 Codes Couleur de la Barre de Filtre
- **🟢 Vert** : Syntaxe correcte, filtre valide
- **🟡 Jaune** : Syntaxe correcte mais avertissement (ex: filtre trop large)
- **🔴 Rouge** : Erreur de syntaxe

#### 🛠️ Fonctionnalités de la Barre de Filtrage
- **Autocomplétion** : `Ctrl+Space` pour voir les options disponibles
- **Historique** : Flèches ↑↓ pour naviguer dans l'historique
- **Favoris** : Bouton étoile pour sauvegarder
- **Clear** : Bouton X pour effacer le filtre

### 🚀 Techniques d'Optimisation

#### ⚡ Bonnes Pratiques de Performance
1. **Filtres spécifiques en premier** : `ip.addr == X.X.X.X and tcp.port == 80`
2. **Éviter les regex complexes** sur de gros fichiers
3. **Utiliser les champs indexés** quand possible
4. **Combiner capture et display filters** pour de très gros volumes

#### 🎯 Stratégies de Filtrage Efficaces
1. **Filtrage en entonnoir** : Large → Spécifique
2. **Filtrage par exclusion** : Éliminer le bruit d'abord
3. **Filtrage temporel** : `frame.time >= "2024-01-01 10:00:00"`
4. **Filtrage par taille** : `frame.len > 1500` pour les gros paquets

### 💡 Points Clés à Retenir
- **Capture filters** : Performances mais risque de perte
- **Display filters** : Flexibilité et sécurité d'analyse
- **Syntaxe stricte** : Respecter les types de données
- **Opérateurs logiques** : Parenthèses pour clarifier la logique
- **Interface intuitive** : Codes couleur et autocomplétion

### 🎮 Exercices Pratiques de Filtrage

#### Exercice 1 : Filtrage de Base
**Objectif** : Identifier tout le trafic web vers Facebook
```bash
# Solution possible
http.host contains "facebook" or dns.qry.name contains "facebook"
```

#### Exercice 2 : Filtrage Complexe
**Objectif** : Trouver les tentatives de connexion échouées vers des serveurs web
```bash
# Solution possible
tcp.flags.syn == 1 and tcp.flags.rst == 1 and tcp.port == 80
```

#### Exercice 3 : Filtrage d'Investigation
**Objectif** : Identifier les communications vers des IPs externes avec transferts volumineux
```bash
# Solution possible
not ip.addr == 192.168.0.0/16 and not ip.addr == 10.0.0.0/8 and frame.len > 1000
```

---

<a id="filtrage-protocoles"></a>
## 🔍 Filtrage : Filtres Protocolaires

### 📖 Énoncé du Problème
**Contexte** : Maintenant que vous maîtrisez les principes du filtrage, il est temps de plonger dans l'analyse spécialisée par protocole. Chaque couche du modèle OSI révèle des informations différentes, et savoir naviguer entre les protocoles IP, TCP, UDP, HTTP et DNS est essentiel pour une investigation forensique efficace.

**Mission** : Maîtriser les filtres spécifiques aux protocoles pour :
- Analyser le trafic au niveau réseau (IP)
- Investiguer les connexions transport (TCP/UDP)
- Décortiquer les communications application (HTTP/DNS)
- Corréler les informations multi-protocoles

### 🎯 Objectifs d'Apprentissage
- **Maîtriser** les filtres spécifiques à chaque protocole
- **Analyser** les headers et champs protocolaires
- **Détecter** les anomalies techniques par couche
- **Corréler** les informations entre protocoles

### 🌐 Filtres IP (Couche Réseau)

#### 📊 Champs IP Essentiels pour l'Investigation

##### 🎯 Adresses Source et Destination
```bash
# Filtrer par adresse IP spécifique
ip.src == 192.168.1.100           # Trafic depuis cette IP
ip.dst == 10.0.0.1                # Trafic vers cette IP
ip.addr == 172.16.1.50            # Trafic depuis OU vers cette IP

# Filtrer par plage réseau
ip.src == 192.168.0.0/16          # Depuis le réseau privé
ip.dst == 10.0.0.0/8              # Vers le réseau 10.x.x.x

# Exclure le trafic local
not ip.addr == 192.168.0.0/16 and not ip.addr == 10.0.0.0/8
```

##### ⏱️ Time To Live (TTL) - Détection d'Anomalies
```bash
# TTL suspects (possible OS fingerprinting ou manipulation)
ip.ttl < 10                       # TTL très faible (routage multiple ou manipulation)
ip.ttl == 64                      # Linux/Unix standard
ip.ttl == 128                     # Windows standard
ip.ttl > 200                      # Valeur anormalement élevée

# TTL pour identifier l'OS à distance
ip.ttl <= 64 and ip.ttl > 32     # Probablement Linux/Unix
ip.ttl <= 128 and ip.ttl > 64    # Probablement Windows
```

##### 🚩 Flags et Options IP
```bash
# Fragments IP (possible évasion ou attack)
ip.flags.mf == 1                  # More Fragments (fragmentation active)
ip.frag_offset > 0                # Offset de fragmentation non-nul
ip.flags.df == 0                  # Don't Fragment désactivé (fragmentation autorisée)

# Options IP (rares, potentiellement malveillantes)
ip.hdr_len > 20                   # Header avec options (> taille standard)
```

#### 🕵️ Techniques d'Investigation IP

**Détection de reconnaissance réseau** :
```bash
# Scan d'adresses (même source, destinations multiples)
ip.src == X.X.X.X and frame.time_delta < 0.1

# Activité anormale depuis une IP
ip.src == SUSPICIOUS_IP
```

**Analyse géographique** :
```bash
# Identifier le trafic international (nécessite GeoIP)
# Configurer d'abord : Edit → Preferences → Name Resolution
```

### 🔌 Filtres TCP et UDP (Couche Transport)

#### 🔗 Filtres TCP pour l'Analyse de Connexions

##### 🚪 Ports et Connexions
```bash
# Ports spécifiques
tcp.port == 80                    # HTTP (source OU destination)
tcp.srcport == 443                # HTTPS (source uniquement)
tcp.dstport == 22                 # SSH (destination uniquement)

# Plages de ports
tcp.port >= 1024 and tcp.port <= 65535    # Ports éphémères
tcp.port < 1024                   # Ports privilégiés

# Ports non-standards pour services connus
tcp.port == 8080 or tcp.port == 8443      # Proxies HTTP/HTTPS alternatifs
```

##### 🏃‍♂️ États de Connexion TCP
```bash
# Établissement de connexion (3-way handshake)
tcp.flags.syn == 1 and tcp.flags.ack == 0    # SYN initial
tcp.flags.syn == 1 and tcp.flags.ack == 1    # SYN-ACK réponse
tcp.flags.ack == 1 and tcp.seq == 1          # ACK final

# Fermeture de connexion
tcp.flags.fin == 1                # Fermeture propre
tcp.flags.rst == 1                # Reset (fermeture brutale)

# Connexions établies (avec données)
tcp.flags == 0x018                # PSH+ACK (données)
```

##### 📊 Métriques de Performance TCP
```bash
# Fenêtres TCP (problèmes de performance)
tcp.window_size == 0              # Fenêtre fermée (problème réseau)
tcp.window_size < 1024            # Fenêtre petite (congestion possible)

# Numéros de séquence (détection d'anomalies)
tcp.seq == 0                      # Possible injection ou manipulation
tcp.analysis.retransmission      # Retransmissions (problèmes réseau)
tcp.analysis.duplicate_ack       # ACK dupliqués (congestion)
```

#### 📡 Filtres UDP pour les Protocoles Sans Connexion

##### 🌐 Services UDP Courants
```bash
# DNS
udp.port == 53                    # Requêtes/réponses DNS
udp.srcport == 53                 # Réponses DNS depuis serveur

# DHCP
udp.port == 67 or udp.port == 68  # Échanges DHCP client/serveur

# Services de résolution
udp.port == 137                   # NetBIOS Name Service
udp.port == 138                   # NetBIOS Datagram Service

# Tunneling potentiel (ports non-standards)
udp.port > 1024 and udp.length > 500   # UDP volumineux sur ports éphémères
```

#### 🔍 Analyse des Flux TCP
```bash
# Suivre une conversation complète
tcp.stream eq 0                   # Stream TCP numéro 0
tcp.stream eq N                   # Remplacer N par le numéro de stream

# Identifier les streams volumineux
tcp.len > 1460                    # Paquets TCP pleine taille (MSS)
```

### 🌐 Filtres Application (HTTP et DNS)

#### 🌍 Filtres HTTP pour l'Analyse Web

##### 📥 Requêtes HTTP
```bash
# Méthodes de requête
http.request.method == "GET"      # Navigation normale
http.request.method == "POST"     # Envoi de données (formulaires, APIs)
http.request.method == "PUT"      # Upload de fichiers
http.request.method == "DELETE"   # Suppression (APIs)

# Hosts et URLs
http.host == "www.example.com"    # Domaine spécifique
http.host contains "google"       # Contient "google"
http.request.uri contains "/admin" # URLs d'administration
http.request.uri matches ".*\.php$" # Fichiers PHP (regex)

# Headers spécifiques
http.user_agent contains "bot"     # User-agents de robots
http.referer contains "evil.com"   # Referers suspects
http.cookie contains "session"     # Cookies de session
```

##### 📤 Réponses HTTP
```bash
# Codes de statut
http.response.code == 200         # Succès
http.response.code == 404         # Non trouvé (reconnaissance)
http.response.code >= 400         # Erreurs client (4xx)
http.response.code >= 500         # Erreurs serveur (5xx)

# Types de contenu
http.content_type contains "text/html"      # Pages web
http.content_type contains "application"    # APIs/données
http.content_type contains "image"          # Images
http.content_type contains "octet-stream"   # Fichiers binaires (suspects)

# Taille de réponse
http.content_length > 1000000     # Réponses volumineuses (>1MB)
```

#### 🌐 Filtres DNS pour l'Analyse de Résolution

##### 🔍 Types de Requêtes DNS
```bash
# Types d'enregistrements
dns.qry.type == 1                 # Type A (IPv4)
dns.qry.type == 28                # Type AAAA (IPv6)
dns.qry.type == 16                # Type TXT (possible exfiltration)
dns.qry.type == 15                # Type MX (mail servers)
dns.qry.type == 5                 # Type CNAME (alias)

# Noms de domaine
dns.qry.name contains ".com"      # Domaines .com
dns.qry.name matches ".*\\.tmp$"  # Domaines suspects .tmp
dns.qry.name.len > 50             # Noms très longs (possible tunneling)

# Classes de requête
dns.qry.class == 1                # Classe IN (Internet) - normal
```

##### 📊 Réponses et Codes DNS
```bash
# Codes de réponse
dns.flags.rcode == 0              # NOERROR (succès)
dns.flags.rcode == 3              # NXDOMAIN (domaine inexistant)
dns.flags.rcode == 5              # REFUSED (refusé par le serveur)

# Types de réponse
dns.flags.response == 1           # Réponses DNS
dns.flags.response == 0           # Requêtes DNS

# Anomalies DNS
dns.flags.truncated == 1          # Réponse tronquée (TCP requis)
dns.flags.authoritative == 1      # Réponse autoritaire
```

### 🔧 Display Filter Expression - Assistant Avancé

#### 🛠️ Utilisation de l'Assistant Intégré
**Menu** : `Analyze → Display Filter Expression`

**Fonctionnalités** :
- **Navigation hiérarchique** des protocoles
- **Types de champs** (integer, string, boolean)
- **Valeurs prédéfinies** pour certains champs
- **Construction automatique** de filtres complexes

**Cas d'usage** :
1. **Exploration** : Découvrir les champs disponibles pour un protocole
2. **Validation** : Vérifier la syntaxe et les valeurs possibles
3. **Apprentissage** : Comprendre la structure des protocoles

### 💡 Techniques de Corrélation Multi-Protocoles

#### 🔗 Corrélation DNS + HTTP
```bash
# Identifier les connexions après résolution DNS
(dns.qry.name contains "suspicious.com") or (http.host == "suspicious.com")

# Détecter le fast flux (domaines changeant d'IP rapidement)
dns.qry.name == "malware.com"
```

#### 🔗 Corrélation TCP + Application
```bash
# Connexions HTTP non-standard
(tcp.dstport != 80 and tcp.dstport != 443) and http

# Trafic chiffré vers ports non-HTTPS
(tcp.dstport != 443) and (tcp.payload[0:3] == 16:03:01)
```

### 💡 Points Clés à Retenir
- **Chaque protocole** révèle des indices différents
- **IP TTL** peut révéler l'OS et la topologie réseau
- **TCP flags** montrent l'état des connexions
- **HTTP User-Agent** révèle souvent les outils d'attaque
- **DNS response codes** indiquent les tentatives de connexion
- **Corrélation multi-protocoles** donne la vue d'ensemble

### 🎮 Scénarios d'Investigation Protocolaire

#### Scénario 1 : Détection de Scan de Ports
**Indicateurs** : Nombreuses connexions TCP avec flag SYN vers ports différents
```bash
# Filtrer les tentatives de connexion
tcp.flags.syn == 1 and tcp.flags.ack == 0

# Identifier la source du scan
ip.src == SCANNER_IP and tcp.flags.syn == 1
```

#### Scénario 2 : Analyse d'Exfiltration DNS
**Indicateurs** : Requêtes DNS avec noms de domaine inhabituellement longs
```bash
# Détecter les requêtes DNS suspectes
dns.qry.name.len > 30 and dns.qry.type == 16

# Analyser les sous-domaines suspects
dns.qry.name contains "base64-like-string"
```

#### Scénario 3 : Investigation Web Malveillante
**Indicateurs** : User-Agent suspect et codes d'erreur répétés
```bash
# Identifier les outils d'attaque
http.user_agent contains "sqlmap" or http.user_agent contains "nikto"

# Détecter les tentatives d'exploitation
http.response.code == 500 and http.request.method == "POST"
```

---

<a id="filtrage-avance"></a>
## ⚡ Filtrage Avancé

### 📖 Énoncé du Problème
**Contexte** : Vous avez maintenant les bases du filtrage protocolaire, mais les attaques modernes utilisent des techniques d'évasion sophistiquées. Pour détecter les activités malveillantes avancées, vous devez maîtriser les opérateurs de recherche avancés, les expressions régulières, et les techniques de corrélation complexes que propose Wireshark.

**Mission** : Maîtriser le filtrage avancé pour :
- Détecter les tentatives d'évasion et d'obfuscation
- Utiliser les expressions régulières pour la recherche de patterns
- Créer des filtres de corrélation temporelle et comportementale
- Automatiser l'analyse avec des profils et boutons personnalisés

### 🎯 Objectifs d'Apprentissage
- **Maîtriser** les opérateurs avancés (contains, matches, in)
- **Utiliser** les expressions régulières pour la détection
- **Créer** des systèmes de filtrage personnalisés
- **Automatiser** l'analyse avec profiles et bookmarks

### 🔍 Opérateurs Avancés de Recherche

#### 🎯 Opérateur "contains" - Recherche de Contenu

**Syntaxe** : `champ contains "chaîne"`

**Cas d'usage pour la sécurité** :
```bash
# Détection de malware par User-Agent
http.user_agent contains "sqlmap"     # Outil SQL injection
http.user_agent contains "nikto"      # Scanner de vulnérabilités
http.user_agent contains "masscan"    # Scanner de ports
http.user_agent contains "bot"        # Activité automatisée

# Détection d'exploitation
http.request.uri contains "../"       # Path traversal
http.request.uri contains "cmd="      # Command injection
http.request.uri contains "<script"   # XSS attempts
http.request.uri contains "union"     # SQL injection

# Analyse DNS suspecte
dns.qry.name contains ".tk"           # Domaines gratuits suspects
dns.qry.name contains "dga-pattern"   # Motifs de DGA
dns.qry.name contains "base64"        # Encoding suspect

# Détection d'exfiltration
http.host contains "pastebin"         # Services de partage
http.host contains "dropbox"          # Cloud storage
http.host contains "mega"             # Services d'upload anonymes
```

**Avantages** :
- **Simplicité** : Recherche de sous-chaînes intuitive
- **Performance** : Relativement rapide sur de gros volumes
- **Flexibilité** : Fonctionne sur tous types de champs texte

#### 🧮 Opérateur "matches" - Expressions Régulières

**Syntaxe** : `champ matches "regex"`

**Patterns de sécurité avancés** :
```bash
# Détection d'adresses IP dans des champs inattendus
http.user_agent matches "\\d+\\.\\d+\\.\\d+\\.\\d+"

# Domaines générés algorithmiquement (DGA)
dns.qry.name matches "^[a-z]{8,}\\.(com|net|org)$"  # 8+ lettres aléatoires

# Détection de commandes système
http.request.uri matches ".*(cmd|exec|system|shell).*"

# Patterns d'exploitation spécifiques
http.request.uri matches ".*\\.(php|asp|jsp)\\?.*=.*"  # Paramètres GET suspects

# User-Agents de bots sophistiqués
http.user_agent matches "Mozilla.*compatible.*"      # Faux navigateurs

# Détection de base64 dans DNS (exfiltration)
dns.qry.name matches "^[A-Za-z0-9+/=]{20,}\\."       # Strings base64-like

# IPs privées en hexadécimal (évasion)
ip.src matches "0x[0-9a-fA-F]{8}"                    # Format hexadécimal IP
```

**Expressions régulières utiles** :
- `\\d+` : Un ou plusieurs chiffres
- `[a-zA-Z]+` : Lettres uniquement
- `.*` : N'importe quoi (joker)
- `^` : Début de chaîne
- `$` : Fin de chaîne
- `{n,m}` : Entre n et m occurrences

#### 📋 Opérateur "in" - Ensembles de Valeurs

**Syntaxe** : `champ in {valeur1 valeur2 valeur3}`

**Applications pratiques** :
```bash
# Ports malveillants connus
tcp.port in {1337 4444 5555 6666 31337}    # Backdoor ports

# IPs blacklistées
ip.src in {1.2.3.4 5.6.7.8 9.10.11.12}    # IPs connues malveillantes

# Codes HTTP d'intérêt
http.response.code in {403 404 500 503}     # Erreurs et blocages

# Méthodes HTTP suspectes
http.request.method in {PUT DELETE TRACE}   # Méthodes d'administration

# TLD suspects
dns.qry.name matches "\\.(tk|ml|ga|cf)$"    # Domaines gratuits

# Ports de backdoors communs
udp.port in {53 69 161 162} and udp.length > 100  # UDP volumineux sur ports standards
```

### 🔤 Fonctions de Transformation

#### 🔄 Fonctions upper() et lower() - Normalisation de Casse

**Utilité** : Contourner l'évasion par variation de casse

```bash
# Détection insensible à la casse
upper(http.host) contains "EVIL"           # Trouve evil, Evil, EVIL, etc.
lower(dns.qry.name) contains "malware"     # Normalise avant recherche
upper(http.user_agent) contains "SQLMAP"   # Tools d'attaque en toute casse

# Recherche de domaines avec variations
lower(http.host) matches ".*facebook.*"    # Typosquatting Facebook
lower(dns.qry.name) contains "google"      # Variantes de Google
```

#### 🔤 Fonction string() - Conversion et Recherche Avancée

**Applications spécialisées** :
```bash
# Recherche dans les adresses IP converties en string
string(ip.src) matches "^192\\.168\\."     # Réseau 192.168.x.x
string(ip.dst) contains "10.0"             # IPs contenant "10.0"

# TTL patterns spécifiques
string(ip.ttl) matches "[02468]$"          # TTL pairs uniquement
string(ip.ttl) matches "^[67]4$"          # TTL 64 ou 74 exactement

# Ports en string pour regex complexes
string(tcp.port) matches "^(80|443|8080)$" # Ports web exacts
```

### 🎯 Techniques d'Investigation Avancées

#### 🕵️ Détection d'Évasion et Obfuscation

**Évasion par fragmentation** :
```bash
# Détection de fragmentation anormale
ip.frag_offset > 0 and ip.flags.mf == 1   # Fragments multiples
frame.len < 100 and ip.frag_offset > 0    # Petits fragments suspects

# Payloads fragmentés pour éviter détection
tcp.len < 50 and tcp.flags.psh == 1       # Petits segments avec données
```

**Évasion par timing** :
```bash
# Activité avec délais réguliers (scripts)
frame.time_delta > 1 and frame.time_delta < 2  # Délais de 1-2 secondes

# Burst de connexions (scan throttled)
tcp.flags.syn == 1 and frame.time_delta < 0.1  # SYN rapprochés
```

**Encoding et obfuscation** :
```bash
# URL encoding excessif
http.request.uri contains "%2E%2E%2F"      # "../" encodé
http.request.uri contains "%3Cscript"      # "<script" encodé

# Double encoding (évasion WAF)
http.request.uri contains "%252E"          # Point double-encodé

# Unicode escaping
http.request.uri matches ".*%u[0-9a-fA-F]{4}.*"  # Unicode escapes
```

#### 🔗 Corrélation Temporelle et Comportementale

**Sessions d'attaque** :
```bash
# Corrélation reconnaissance → exploitation
(dns.qry.name contains "target.com") or 
(tcp.dstport == 80 and ip.dst == TARGET_IP) or
(http.response.code >= 400 and http.host == "target.com")

# Séquence d'exploitation typique
tcp.flags.syn == 1 and tcp.dstport in {21 22 23 80 443 3389}  # Port scan
```

**Patterns temporels suspects** :
```bash
# Activité nocturne (heures locales inhabituelles)
frame.time >= "2024-01-01 02:00:00" and frame.time <= "2024-01-01 05:00:00"

# Activité le weekend (contexte entreprise)
# Nécessite corrélation externe avec calendrier
```

### 🔖 Bookmarks et Boutons de Filtrage

#### 📚 Création et Gestion des Bookmarks

**Procédure** :
1. Créer un filtre complexe dans la barre
2. Cliquer sur l'icône "Bookmark" (⭐)
3. Nommer le bookmark de manière descriptive
4. Organiser par catégories

**Exemples de bookmarks utiles** :
```bash
# Sécurité - Reconnaissance
"tcp.flags.syn == 1 and tcp.flags.ack == 0 and tcp.dstport in {21 22 23 80 443}"

# Sécurité - Exfiltration DNS
"dns.qry.name.len > 30 or dns.qry.type == 16"

# Sécurité - Web Attacks
"http.request.method == 'POST' and (http.request.uri contains 'admin' or http.response.code >= 400)"

# Performance - Problèmes réseau
"tcp.analysis.retransmission or tcp.analysis.duplicate_ack or tcp.window_size == 0"
```

#### 🔘 Boutons de Filtrage Personnalisés

**Avantages** :
- **Accès rapide** : Un clic pour appliquer des filtres complexes
- **Visibilité** : Boutons colorés pour différentes catégories
- **Workflow** : Organisation de l'analyse par étapes

**Configuration** :
1. `View → Filter Toolbar` → Activer si nécessaire
2. Click-droit dans la zone des boutons → "Add Filter Button"
3. Configurer nom, filtre, et couleur

**Exemples de boutons utiles** :
- 🔴 **Malware Traffic** : `http.user_agent contains "bot" or dns.qry.name.len > 50`
- 🟡 **Web Attacks** : `http.response.code >= 400 or http.request.uri contains "../"`
- 🟢 **Normal Traffic** : `tcp.port in {80 443} and http.response.code == 200`
- 🔵 **DNS Issues** : `dns.flags.rcode != 0 or dns.qry.name contains ".tk"`

### 🔧 Profils Wireshark pour Investigations Spécialisées

#### 👤 Concept des Profils

**Utilité** : Adapter l'interface et la configuration selon le type d'investigation

**Composants d'un profil** :
- **Coloring rules** : Mise en évidence visuelle
- **Filtres pré-configurés** : Boutons et bookmarks
- **Colonnes personnalisées** : Affichage optimisé
- **Préférences** : Résolution de noms, formats d'affichage

#### 🛠️ Profils Spécialisés Recommandés

**Profil "Malware Analysis"** :
- Coloring rules pour le trafic C2
- Boutons pour DNS tunneling, HTTP beaconing
- Colonnes : IP geolocation, TLS fingerprints
- Résolution DNS désactivée (éviter la pollution)

**Profil "Incident Response"** :
- Coloring rules pour les codes d'erreur HTTP
- Boutons pour reconnaissance, exploitation
- Colonnes : Timeline détaillée, flow analysis
- Expert info activé pour les anomalies

**Profil "Network Forensics"** :
- Coloring rules pour les protocoles rares
- Boutons pour l'analyse performance
- Colonnes : Latence, retransmissions, window sizes
- Statistiques avancées activées

#### ⚙️ Configuration d'un Profil Investigation

**Menu** : `Edit → Configuration Profiles`

**Étapes** :
1. **Créer** un nouveau profil
2. **Configurer les Coloring Rules** (`View → Coloring Rules`)
3. **Créer des boutons** de filtrage spécialisés
4. **Personnaliser les colonnes** (`Colonnes → Préférences`)
5. **Configurer les préférences** de résolution et d'affichage

### 💡 Points Clés à Retenir
- **Opérateurs avancés** permettent une détection fine
- **Expressions régulières** identifient les patterns complexes
- **Corrélation temporelle** révèle les séquences d'attaque
- **Bookmarks** accélèrent l'investigation répétitive
- **Profils** adaptent Wireshark aux besoins spécifiques

### 🎮 Scénarios d'Investigation Avancée

#### Scénario 1 : Détection de DGA (Domain Generation Algorithm)
**Contexte** : Malware générant des domaines algorithmiquement

**Filtres avancés** :
```bash
# Domaines avec pattern DGA
dns.qry.name matches "^[a-z]{8,15}\\.(com|net|org)$"

# Requêtes DNS volumineuses et répétitives
dns and frame.time_delta < 1 and string(ip.src) == "INFECTED_HOST"

# Codes NXDOMAIN élevés (domaines inexistants)
dns.flags.rcode == 3 and ip.src == SUSPECT_IP
```

#### Scénario 2 : Analyse de Backdoor HTTP
**Contexte** : Communication C2 via HTTP pour éviter la détection

**Filtres avancés** :
```bash
# User-Agents suspects avec timing régulier
http.user_agent matches "Mozilla/4\\.0.*compatible" and frame.time_delta > 300

# POST vers URLs inhabituelles
http.request.method == "POST" and http.request.uri matches "/[a-z]{1,5}\\.php$"

# Réponses avec contenu encoded
http.response and (http.content_encoding contains "gzip" or 
                   http.transfer_encoding contains "chunked")
```

#### Scénario 3 : Investigation d'Exfiltration DNS
**Contexte** : Données exfiltrées via requêtes DNS

**Filtres avancés** :
```bash
# Sous-domaines longs avec pattern base64
dns.qry.name matches "^[A-Za-z0-9+/=]{20,}\\.[a-z]+\\.(com|net)$"

# Volume élevé vers domaine spécifique
dns.qry.name contains "suspicious-domain.com"

# Timing d'exfiltration (requêtes régulières)
dns and ip.src == COMPROMISED_HOST and frame.time_delta > 5 and frame.time_delta < 15
```

---

## 🚀 Conseils d'Utilisation Avancés

### 📝 Méthodologie d'Investigation Professionnelle

#### Phase 1 : Reconnaissance Statistique (10-15 minutes)
1. **Vue d'ensemble** : `Statistics → Protocol Hierarchy`
2. **Identification des flux** : `Statistics → Conversations`  
3. **Cartographie des endpoints** : `Statistics → Endpoints`
4. **Résolutions DNS** : `Statistics → Resolved Addresses`

#### Phase 2 : Filtrage Progressif (20-30 minutes)
1. **Éliminer le bruit** : Filtrer le trafic légitime connu
2. **Focaliser sur les anomalies** : Protocoles/ports/tailles inhabituels
3. **Analyse temporelle** : Identifier les pics et patterns
4. **Corrélation multi-protocoles** : DNS → TCP → HTTP

#### Phase 3 : Investigation Détaillée (30+ minutes)
1. **Reconstruction de sessions** : `tcp.stream eq X`
2. **Analyse des payloads** : Décodage et extraction d'artefacts
3. **Timeline forensique** : Séquencement des événements
4. **Attribution et impact** : Identification des machines compromises

#### Phase 4 : Documentation et IOCs (15 minutes)
1. **Screenshots** des découvertes clés
2. **Export des objets** HTTP/FTP pour analyse malware
3. **Génération d'IOCs** (IPs, domaines, hashes)
4. **Timeline d'incident** pour le rapport

### ⚡ Raccourcis et Astuces Avancés

#### ⌨️ Raccourcis Productivité
- **Ctrl+Shift+F** : Recherche dans tous les champs simultanément
- **Ctrl+G** : Aller au paquet numéro X
- **Ctrl+Left/Right** : Naviguer dans l'historique des filtres
- **F8** : Paquet suivant en conversation
- **Shift+F8** : Paquet précédent en conversation

#### 🎨 Techniques de Visualisation
- **Coloring Rules** : `View → Coloring Rules` pour la mise en évidence
- **Time Display Format** : `View → Time Display Format` pour l'analyse temporelle
- **Column Configuration** : Ajouter des colonnes pour les champs fréquents
- **Graph Analysis** : `Statistics → I/O Graph` pour l'analyse temporelle

#### 🔍 Analyse de Performance
- **Expert Info** : `Analyze → Expert Info` pour les anomalies automatiques
- **Flow Graph** : `Statistics → Flow Graph` pour visualiser les conversations
- **TCP Stream Graph** : `Statistics → TCP Stream Graph` pour l'analyse performance

### 🛠️ Automatisation et Scripting

#### 📜 Scripts tshark pour l'Automatisation
```bash
# Extraction automatique des IOCs
tshark -r capture.pcap -Y "http.host" -T fields -e http.host | sort | uniq

# Analyse des User-Agents suspects
tshark -r capture.pcap -Y "http.user_agent" -T fields -e http.user_agent | grep -i "bot\|crawler\|scan"

# Détection automatique de DNS tunneling
tshark -r capture.pcap -Y "dns.qry.name.len > 30" -T fields -e dns.qry.name

# Export des objets HTTP
tshark -r capture.pcap --export-objects http,extracted_objects/
```

#### 🔧 Intégration avec SIEM/SOC
- **Export JSON** : `tshark -T json` pour intégration SIEM
- **Alerts Suricata** : Corrélation avec les alertes IDS
- **GeoIP Integration** : Enrichissement avec données géographiques
- **Threat Intelligence** : Croisement avec feeds IOC

### 📚 Ressources pour Approfondir

#### 🎓 Formation Avancée
- **SANS FOR572** : Advanced Network Forensics and Analysis
- **Wireshark Certified Network Analyst** : Certification officielle
- **Malware Traffic Analysis** : [malware-traffic-analysis.net](https://malware-traffic-analysis.net)
- **PacketBomb** : Exercices pratiques d'analyse

#### 🔧 Outils Complémentaires
- **NetworkMiner** : Analyse forensique automatisée
- **Zeek (Bro)** : Analyse de trafic en temps réel
- **Suricata/Snort** : Détection d'intrusion
- **Rita** : Analyse comportementale des logs réseau

#### 📖 Documentation Technique
- **Wireshark Display Filter Reference** : Documentation officielle
- **RFC des protocoles** : Spécifications techniques
- **MITRE ATT&CK** : Techniques d'attaque réseau
- **NIST Cybersecurity Framework** : Méthodologies de réponse

---

## 🎖️ Conclusion

Ce guide vous a présenté les techniques avancées d'analyse de paquets avec Wireshark dans un contexte de cybersécurité opérationnelle. Vous maîtrisez maintenant :

### 🎯 Compétences Acquises
- **Analyse statistique** pour la détection d'anomalies
- **Filtrage avancé** avec opérateurs et expressions régulières
- **Investigation multi-protocoles** (IP, TCP, UDP, HTTP, DNS)
- **Techniques de corrélation** temporelle et comportementale
- **Automatisation** de l'analyse avec profils et scripts

### 🚀 Prochaines Étapes
1. **Pratiquez** avec des captures de malware réel
2. **Automatisez** vos analyses avec des scripts tshark
3. **Intégrez** Wireshark dans votre workflow SOC
4. **Partagez** vos découvertes avec la communauté

### 💪 Pour Aller Plus Loin
- Participez à des **CTF Network Forensics**
- Contribuez à des **projets open source** d'analyse réseau
- Développez vos propres **plugins Wireshark**
- Créez votre **lab d'analyse** avec trafic malveillant contrôlé

---

*Ce guide a été créé à partir du contenu TryHackMe et d'articles de la communauté - Adapté pour un usage professionnel en cybersécurité opérationnelle.*

**Version** : 1.0 - Guide Packet Operations Complet  
**Dernière mise à jour** : Septembre 2025  
**Auteur** : Pmichel74  
**Licence** : Usage éducatif et professionnel
