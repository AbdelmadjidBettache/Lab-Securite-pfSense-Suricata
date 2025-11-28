# 🛡️ Déploiement d'Infrastructure Sécurisée : pfSense & IDS Suricata

## 📖 Description du Projet
Ce projet consiste en la mise en place d'une architecture réseau sécurisée et segmentée, utilisant un pare-feu **pfSense** et le système de détection d'intrusion (IDS/IPS) **Suricata**.

L'objectif principal était de simuler un environnement d'entreprise, de configurer des règles de filtrage strictes, et d'éprouver la sécurité via des simulations d'attaques réelles (Red Teaming vs Blue Teaming).

## 🏗️ Architecture
L'infrastructure a été virtualisée (VirtualBox) et segmentée en trois zones distinctes :

* **WAN :** Accès Internet (NAT).
* **LAN (Zone Trust) :** Client Ubuntu (`192.168.1.100`).
* **OPT1 (Zone Untrust/DMZ) :** Attaquant Kali Linux (`172.16.10.100`).

<img width="980" height="534" alt="image" src="https://github.com/user-attachments/assets/192bbd32-fd60-4490-ac05-8168cbccd2c2" />


## 🛠️ Technologies & Outils
* **Firewall :** pfSense 2.7.2 (Community Edition).
* **IDS/IPS :** Suricata (avec règles Emerging Threats Open).
* **Attaque / Audit :** Kali Linux (Nmap, Hping3).
* **Client :** Ubuntu Desktop.
* **Protocoles :** SSH, ICMP, TCP/UDP, HTTP.

## 🚀 Réalisations Clés

### 1. Configuration Réseau & Pare-feu
* Segmentation réseau stricte via interfaces virtuelles.
* Configuration du service DHCP pour LAN et OPT1.
* Mise en place de règles de pare-feu granulaires (autorisations sélectives).
* Sécurisation de l'accès administratif (SSH avec clés/mot de passe).

### 2. Déploiement de l'IDS Suricata
* Installation et intégration du package Suricata sur pfSense.
* Optimisation système : Désactivation du *Hardware Offloading* (Checksum/TCP Segmentation) pour éviter les faux négatifs.
* Configuration des jeux de règles (Rulesets) : `emerging-scan`, `emerging-dos`, `emerging-exploit`.

### 3. Simulation d'Attaques & Détection
Des scénarios d'attaque ont été lancés depuis la zone *Untrust* (Kali) vers la zone *Trust* (Ubuntu) pour valider la détection.

* **Scénario A : Scan de reconnaissance (Nmap)**
    * *Attaque :* Scan agressif de ports et versions (`nmap -sS -sV`).
    * *Défense :* Détection de la signature "ET INFO Python SimpleHTTP ServerBanner" et "ET SCAN".
* **Scénario B : Déni de Service (DoS)**
    * *Attaque :* Flood ICMP/TCP (`hping3 --flood`).
    * *Défense :* Création de règles personnalisées Suricata pour détecter les flux anormaux (`alert icmp any any -> any any...`).

## 🔧 Troubleshooting & Résolution de Problèmes
Un défi majeur rencontré durant le lab a été l'absence d'alertes IDS malgré l'attaque.
* **Analyse :** Le pare-feu bloquait les paquets sur l'interface OPT1 *avant* qu'ils n'atteignent l'interface LAN écoutée par Suricata.
* **Résolution :** Modification de l'architecture de surveillance et ajustement des règles de filtrage pour permettre l'inspection profonde des paquets (DPI).

## ⚠️ Disclaimer
Ce projet a été réalisé dans un environnement de laboratoire isolé et contrôlé à des fins purement éducatives.

---
*Projet réalisé par [Abdelmadjid Bettache] - 2025*
