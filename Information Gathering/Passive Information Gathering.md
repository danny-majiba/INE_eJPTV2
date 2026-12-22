# Passive Information Gathering

## 1. Website recon & Footpriting

<aside>
💡

La collecte passive d’informations est une étape cruciale lors d’un test d’intrusion. Elle permet de dresser une vue d’ensemble structurée de la cible avant de lancer des actions de reconnaissance plus actives ou de tenter d’exploiter d’éventuelles vulnérabilités. En s’appuyant sur des sources accessibles publiquement, le testeur peut repérer les noms de domaine, les sous-domaines, les adresses IP, les technologies utilisées et les informations déjà exposées en ligne. Cette première analyse aide à mieux comprendre la surface d’attaque et à préparer la suite du test de manière méthodique.  

</aside>

#### C’est qu’on doit chercher pour la collecte d’information passive

- L’adresse IP
- Les Dossiers cacher
- Nom
- L’adresse email
- Le numéro de téléphone de l’entreprise
- L’adresse physique de l’entreprise
- La technologie utiliser sur leur site ou plateforme en ligne

### OUTILS

#### Host

**`host`** est un outil en ligne de commande qui interroge le DNS pour trouver les adresses IP d’un nom de domaine ou effectuer une recherche inverse à partir d’une adresse IP

```jsx
host domaine.com
```

![host.jpg](image/host.jpg)

- Robots.txt

**`robots.txt`** est un fichier placé à la racine d’un site web qui indique aux robots d’indexation les pages ou répertoires qu’ils peuvent explorer. Ces consignes sont publiques et ne protègent pas l’accès aux contenus.

![Robots.jpg](image/Robots.jpg)

#### Sitemap.xml

Search ingenering

**`sitemap.xml`** est un fichier qui répertorie les pages importantes d’un site web afin d’aider les moteurs de recherche à les découvrir et à les explorer.

```jsx
https://domaine.com/sitemap.xml
```

![Sitemap.jpg](image/Sitemap.jpg)

Deux extension a installer dans le navigateur pour connaitre la technologie utiliser sur un site web

1. Builtwith
2. Wappalyzer

#### Builtwith

**BuiltWith** est un service en ligne qui aide à identifier les technologies utilisées par un site web, comme son CMS, ses outils d’analyse, ses serveurs ou ses bibliothèques JavaScript.

![Screenshot 2026-11-28 034104.png](image/Screenshot_2026-11-28_034104.png)

#### Wappalyzer

**Wappalyzer** est un outil qui détecte les technologies utilisées par un site web, comme son CMS, son serveur web, ses bibliothèques JavaScript ou ses outils d’analyse.

![wappalyzer.png](image/wappalyzer.png)

#### Whatweb

**WhatWeb** est un outil de reconnaissance qui identifie les technologies utilisées par un site web, comme son serveur, son CMS, ses frameworks et certains composants. Il peut analyser une URL depuis la ligne de commande.

```jsx
whatweb domaine.com
```

![Whatweb.jpg](image/Whatweb.jpg)

#### httrack

un outil qui permet de copier un site web pour analyser en profondeur le code source

![httrack.jpg](image/httrack.jpg)

#### Whois

**WHOIS** est un service qui permet de consulter les informations publiques d’enregistrement d’un nom de domaine ou d’une adresse IP, comme le registrar, les dates d’enregistrement et parfois les coordonnées associées. Les données disponibles varient selon les règles de confidentialité et le registre concerné.  

![whois.jpg](image/whois.jpg)

Rechercher en ligne via le site: 

```jsx
who.is
```

#### Website footprinting with Netcraft

```jsx
https://www.netcraft.com/
resources | research_tools 
```

### DNS Recon

**DNSRecon** est un outil de reconnaissance DNS qui aide à recueillir des informations publiques sur un domaine, comme ses enregistrements DNS et ses sous-domaines.

commande line :

```jsx
dnsrecon -d domaine.com
```

![resultat](image/Dnsrecon.jpg)

resultat

Recherche en ligne avec le site: 

```jsx
dnsdumpster.com
```

### WAF Detection avec wafw00f

**Wafw00f** est un outil qui aide à détecter la présence d’un pare-feu applicatif web (WAF) sur un site et, parfois, à identifier son fournisseur. Il envoie des requêtes HTTP pour analyser les réponses du serveur.  

```jsx
wafw00f domaine.com
```

![wafw00f.jpg](image/wafw00f.jpg)

### Enumerations de sous domaine avec sublist3r

**Sublist3r** est un outil de reconnaissance qui recherche des sous-domaines publics associés à un nom de domaine à partir de sources ouvertes. Il aide à repérer les éléments visibles de la surface d’attaque d’une organisation.

```jsx
sublist3r -d domaine.com
```

Search ingenering

```jsx
sublist3r -d domaine.com -e google,yahoo
```

![Sublist3r.jpg](image/Sublist3r.jpg)

### Google Dorks

Les **Google Dorks** sont des requêtes avancées qui utilisent des opérateurs de recherche pour trouver des pages ou des fichiers précis indexés par Google. Elles peuvent aider à repérer des informations publiquement accessibles, mais ne donnent pas accès aux contenus protégés

- limiter les résultats sur un domaine en particulier

```jsx
site:ine.com
```

- Rechercher uniquement les sous domaines d’un site a audite

```jsx
site:*.ine.com
```

- limiter la recherche sur un titre

```jsx
site:*.ine.com intitle:admin
```

- limiter la recherche sur un sous domaine, un type de fichier

```jsx
site:*.ine.com filetype:pdf
```

i

```jsx
intitle:index of
```

voir le cache d’un site

```jsx
via l'operateur
cache:ine.com
```

```jsx
via le site web:
https://web.archive.org
```

h

```jsx
inurl:auth_user_file.txt
```

### Email Harvesting with theHarvester

- c’est un processus d’énumération de l’adresse email d’un domaine

```jsx
theHarvester -d hackersploit.org -b crtsh -p
```

Leaked Password Databases

```jsx
https://haveibeenpwned.com/
```
