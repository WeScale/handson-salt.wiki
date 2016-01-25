# SaltStack Hands on

# Introduction

Pour ce Hands on, nous allons gérer une infrastructure avec SaltStack. Notre but est de déployer de façon automatisé une stack web complète. 

* Salt master - pour orchestrer notre infrastructure
* HAProxy - pour répartir la charge
* Tomcat x2 - pour héberger l'application click count
* Redis - pour la base de données

Dans la suite de ce document, nous ferons référence aux machines par leur nom:

* teamX-master.gcp.wescale.fr: notre master accessible en ssh
* teamX-redis: instance redis de l'équipe
* teamX-haproxy: instance haproxy de l'équipe
* teamX-tomcatN x2: instances tomcat de l'équipe


