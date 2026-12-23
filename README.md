# Debian Apache 2.4 Hardening Lab

Audit puis durcissement d'un serveur Web **Apache 2.4.59** sous **Debian**, réalisé dans un réseau de laboratoire isolé avec **VMware Workstation**. Les captures ci-dessous suivent le déroulement du travail, de la découverte des hôtes à la vérification de la configuration durcie.

> Les commandes et adresses IP sont celles du réseau privé du laboratoire. Ne lancer les scans que sur des systèmes que vous possédez ou pour lesquels vous avez une autorisation explicite.

## Environnement

| Rôle | OS / outil | Adresse / détail |
| :--- | :--- | :--- |
| **Cible** | Debian 64-bit | `192.168.28.141` — Apache HTTPD `2.4.59`, TCP/80 |
| **Audit** | Ubuntu / Kali Linux | Nmap 7.94SVN, scripts NSE, `curl` |
| **Administration** | VMware Console / SSH | Configuration Debian dans `/etc/apache2/` |

## Parcours du laboratoire

### 1. Découverte des hôtes du réseau

Une première découverte Nmap identifie les machines actives dans le sous-réseau VMware `192.168.28.0/24`. La cible retenue pour la suite est `192.168.28.141`.

```bash
sudo nmap -sn 192.168.28.0/24 -oA scan-reseau
```

`-sn` effectue une découverte d'hôtes sans scan de ports; `-oA` conserve les résultats dans les formats Nmap usuels.

![Découverte des hôtes du réseau de laboratoire](docs/images/01-network-discovery.png)

La capture suivante montre des essais sur différentes adresses et plages, dont `192.168.1.0/24`. Il faut confirmer l'interface et le sous-réseau réellement utilisés par les VM avant de conclure qu'une cible est absente; dans ce lab, la cible retenue est `192.168.28.141`.

![Vérification de la plage d'adresses et des hôtes actifs](docs/images/02-subnet-discovery.png)

### 2. Identification des services et empreinte système

La détection de services et l'estimation de l'OS permettent de préciser la surface exposée. La capture montre notamment les ports SSH et HTTP ouverts et une empreinte Linux estimée par Nmap. La détection d'OS est une estimation, pas une identification certaine.

```bash
sudo nmap -O 192.168.28.141
```

![Énumération initiale des services et estimation de l'OS](docs/images/03-service-os-enumeration.png)

### 3. État initial du service HTTP

Les scripts NSE HTTP récupèrent le titre de la page et les en-têtes de réponse. Avant durcissement, l'en-tête `Server` divulgue `Apache/2.4.59 (Debian)`.

```bash
sudo nmap -p 80 --script http-title,http-headers 192.168.28.141
```

![Titre HTTP et en-têtes exposés avant durcissement](docs/images/04-http-baseline-headers.png)

L'accès depuis un navigateur confirme que le serveur répond et sert encore la page d'accueil Debian par défaut (« It works! »).

![Page d'accueil Apache Debian avant durcissement](docs/images/06-default-web-page.png)

### 4. Vérifications NSE ciblées

Un scan complémentaire utilise la détection de version, les scripts par défaut et la catégorie `vuln` sur le port HTTP de la cible du laboratoire.

```bash
sudo nmap -sV -sC -p 80 --script vuln 192.168.28.141
```

![Résultats et erreurs des scripts NSE pendant l'audit HTTP](docs/images/05-nmap-vulnerability-scripts.png)

Dans cette exécution, certains scripts n'ont pas détecté de vulnérabilité, tandis que d'autres ont retourné une erreur d'exécution. **Une erreur de script ou un résultat négatif ne prouve pas l'absence de vulnérabilité** : ces résultats doivent être consignés comme une limite du test, puis complétés par des vérifications adaptées.

### 5. Mise en place du durcissement Apache

Un fichier de configuration dédié est créé dans `/etc/apache2/conf-available/hardening.conf`. Les directives visibles dans les captures réduisent la divulgation de version et de signature :

```apache
ServerName 127.0.0.1
ServerTokens Prod
ServerSignature Off
```

La configuration Debian existante (`security.conf`) est également inspectée afin d'éviter des directives contradictoires. Le fichier `hardening.conf` est activé avec `a2enconf`.

![Création et activation de la configuration hardening.conf](docs/images/07-hardening-config-deployment.png)

La capture suivante montre les directives configurées dans le fichier dédié.

![Directives Apache de réduction de divulgation](docs/images/09-hardening-directives.png)

### 6. Validation et vérification après changement

Après l'activation, la syntaxe est contrôlée et Apache est redémarré. Le résultat `Syntax OK` confirme que la configuration peut être chargée; la vérification des processus et de l'écoute sur le port 80 confirme que le service reste démarré.

```bash
sudo /usr/sbin/apache2ctl configtest
sudo systemctl restart apache2
sudo ss -ltnp | grep ':80'
```

![Contrôle de la configuration et redémarrage du service](docs/images/08-config-validation-and-restart.png)

Enfin, une requête HTTP vérifie la disponibilité du site et l'en-tête `Server`. La réponse `HTTP/1.1 200 OK` et la valeur générique `Server: Apache` montrent que le service répond sans exposer la version dans cet en-tête.

```bash
curl -i http://192.168.28.141 | head -n 15
```

![Vérification HTTP après durcissement avec curl](docs/images/10-curl-post-hardening.png)

## Résultats et limites des preuves

- **Observé avant durcissement :** port HTTP accessible, page Debian par défaut et version Apache divulguée dans l'en-tête.
- **Observé après durcissement :** configuration syntaxiquement valide, service toujours actif et en-tête `Server` ne révélant plus la version.
- **À documenter pour compléter le rapport :** les captures fournies ne montrent pas la désactivation des modules `status` et `autoindex`, ni l'ajout et le contrôle d'en-têtes de sécurité avec `mod_headers`. Ces points ne sont donc pas présentés ici comme validés.
