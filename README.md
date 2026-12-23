# Debian Apache 2.4 Hardening Lab

Audit et durcissement d'un serveur web **Apache 2.4.59** sous **Debian** dans un laboratoire isolé (**VMware Workstation**).

## Environnement

| Rôle | OS / Outil | IP / Détail |
| :--- | :--- | :--- |
| **Cible** | Debian 64-bit | `192.168.28.141` (`80/tcp` — Apache httpd `2.4.59`) |
| **Audit** | Ubuntu / Kali Linux | Nmap, scripts NSE, `curl` |
| **Administration** | Console VMware / SSH | Gestion via `root` (`/usr/sbin/*`) |

---

## Objectifs

1. Cartographier la surface d'exposition HTTP (`80/tcp`) et évaluer les pistes via Nmap NSE.
2. Réduire la surface d'attaque en désactivant les modules Apache non requis (`status`, `autoindex`).
3. Supprimer la fuite d'informations sur la version et l'OS (`ServerTokens Prod`, `ServerSignature Off`).
4. Résoudre les conflits de configuration par défaut (`security.conf` vs `hardening.conf`).
5. Ajouter les en-têtes de sécurité HTTP via `mod_headers`.
6. Valider chaque changement par des tests locaux et réseau (`apache2ctl configtest`, `curl`, Nmap).

---

## 1. Reconnaissance & Audit (Nmap / NSE)

```bash
sudo nmap -sV -sC -p 80 --script vuln 192.168.28.141
```
