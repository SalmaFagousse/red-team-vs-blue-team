# Red Team vs Blue Team : infrastructure Active Directory

Un laboratoire où je joue les deux rôles : **j'attaque**, puis **je regarde ce que la défense a vraiment détecté**.

## L'idée

Une règle de détection qui existe ne veut pas dire qu'elle fonctionne. Je voulais mesurer la couverture réelle.

## Ce que j'ai fait

🏗️ Monté un domaine **Active Directory** virtuel sur Windows Server.

⚔️ Mené des attaques depuis **Kali Linux** avec **Metasploit**.

🛡️ Analysé les alertes de l'IDS **Suricata** et corrélé les événements dans **Splunk**.

📊 Comparé ce qui a été attaqué avec ce qui a été détecté.

## Outils

`Kali Linux` `Metasploit` `Windows Server` `Active Directory` `Suricata` `Splunk`

## Ce que j'ai appris

Les attaques qui passent inaperçues sont les plus instructives : ce sont elles qui indiquent quelles règles de détection écrire ensuite.

Projet réalisé dans un environnement de laboratoire isolé, à but pédagogique.
