---
title: Application External Testing
nav: External Testing
modified_at: 2026-12-01 00:00:00
tags: security pentest load-test procedures
---

- [English version](#english-version)
- [Version française](#version-francaise)

## 🇬🇧 English version {#english-version}

### Testing my application that is running on Scalingo

#### Can I run a load test on my application that is running on Scalingo?

You can run a load test / smoke test / endurance test on your application under the following conditions:

1. Contact [Scalingo Support](https://scalingo.com/fr/contact) or use the support chat.
2. Your request should include the following information:
   - The application name on Scalingo,
   - The Scalingo region where the application is hosted,
   - The source IPs of the requests,
   - The target public URLs that will be used,
   - Number of requests per minute,
   - Size of the payload of each request,
   - Time slot in which the load test is planned. Note that the test should only be run during business hours - 09:00 to 12:00 and 14:00 to 18:00 (CET/CEST, Europe/Paris timezone). The test must have a specific start and end time.
   - Please include any information you think may be useful to assess your request.
3. We will reply within 7 business days to give you the authorization or suggest you another time period.

{% include security_testing_warning.md %}

#### I want to have a pentest on my application that is running on Scalingo, what do I do?

A pentest (or intrusion test) is a professional service that you hire to find vulnerabilities in your application.

This service is governed by an agreement binding all three parties involved:
the customer, the pentesting company and Scalingo. The agreement defines the
scope and duration of the pentest and sets out several restrictions.

{% note %}
By default, and to speed up requests, **Scalingo will offer you its audit agreement template**. The document will be systematically transferred to you for review and approval before signature.

If you or your service provider prefer to use your own audit agreement template, it is possible to transfer it to us. It will then be evaluated internally by our competent departments. Additional time may be required to process the request fully.
{% endnote %}

For example:

- Restriction to the application and databases of the user
- Should not disrupt the normal working of the platform
- No use of social engineering, physical intrusion...

##### You need to use your own agreement: procedure to follow

1. Send the authorization document (signed by the customer and the pentesting
   service provider) to the Security Team at [security@scalingo.com](mailto:security@scalingo.com).
2. We will reply within 7 business days to either grant authorization or propose
   an alternative timeframe if the requested date conflicts with other scheduled
   activities or if the submitted agreement requires mandatory revisions.
3. Let your service provider do the job
4. If there are any items in the report that would be of interest to Scalingo,
   please send us the information so that we can act accordingly

{% include security_testing_warning.md %}

## 🇫🇷 Version française {#version-francaise}

### Tester mon application hébergée sur Scalingo {#fr-testing-application}

#### Puis-je effectuer un test de charge sur mon application hébergée sur Scalingo ? {#fr-load-testing}

Vous pouvez effectuer un test de charge, un test rapide (« smoke test ») ou un
test d'endurance sur votre application, sous réserve des conditions suivantes :

1. Contactez le [support Scalingo](https://scalingo.com/fr/contact) ou utilisez
   le chat du support.
2. Votre demande doit inclure les informations suivantes :
   - Le nom de l'application sur Scalingo ;
   - La région Scalingo où elle est hébergée ;
   - Les adresses IP sources des requêtes ;
   - Les URL publiques cibles qui seront utilisées ;
   - Le nombre de requêtes par minute ;
   - La taille de la charge utile de chaque requête ;
   - Le créneau prévu pour le test. Le test doit être effectué pendant les
     heures ouvrées, de 09 h à 12 h et de 14 h à 18 h (CET/CEST, fuseau
     Europe/Paris). Il doit avoir une heure de début et de fin précises ;
   - Toute autre information utile à l'évaluation de votre demande.
3. Nous vous répondrons sous 7 jours ouvrés pour vous donner notre autorisation
   ou vous proposer un autre créneau.

{% note %}
Veuillez planifier les tests d'intrusion à l'avance et suivre la procédure
décrite ici. Les tests effectués en dehors du processus approuvé déclencheront
nos mécanismes d'alerte et de protection, par exemple le blocage de l'adresse
IP de test, une surveillance renforcée de l'application ou la suspension du
compte. Pour éviter toute interruption de service, contactez-nous afin
d'organiser et de faire autoriser vos tests au préalable.
{% endnote %}

#### Je souhaite faire réaliser un test d'intrusion (« pentest ») sur mon application hébergée sur Scalingo : que dois-je faire ? {#fr-pentest}

Un test d'intrusion (« pentest ») est une prestation professionnelle que vous
confiez à un prestataire afin qu'il recherche des vulnérabilités dans votre
application.

Cette prestation est régie par un accord engageant les trois parties : le
client, la société chargée du test et Scalingo. Le document définit notamment
le périmètre et la durée du test ainsi que plusieurs restrictions.

{% note %}
Par défaut, afin d'accélérer le traitement des demandes, **Scalingo vous
proposera son modèle d'accord d'audit**. Le document vous sera transmis pour
examen et approbation avant signature.

Si vous ou votre prestataire préférez utiliser votre propre modèle d'accord
d'audit, vous pouvez nous le transmettre. Il sera évalué par nos équipes
compétentes. Son traitement peut nécessiter un délai supplémentaire.
{% endnote %}

Exemples de restrictions :

- Le test doit se limiter à l'application et aux bases de données du client ;
- Il ne doit pas perturber le fonctionnement normal de la plateforme ;
- Aucune ingénierie sociale ni intrusion physique n'est autorisée.

##### Vous souhaitez utiliser votre propre accord : procédure à suivre {#fr-own-agreement}

1. Envoyez à l'équipe Sécurité, à [security@scalingo.com](mailto:security@scalingo.com),
   le document d'autorisation signé par le client et le prestataire chargé du test.
2. Nous répondrons sous 7 jours ouvrés pour accorder l'autorisation ou proposer
   un autre créneau si la date demandée entre en conflit avec d'autres
   opérations prévues, ou si l'accord soumis doit être modifié.
3. Laissez votre prestataire réaliser le test.
4. Si le rapport contient des éléments qui pourraient intéresser Scalingo,
   transmettez-nous ces informations afin que nous puissions agir en conséquence.

{% note %}
Veuillez planifier les tests d'intrusion à l'avance et suivre la procédure
décrite ici. Les tests effectués en dehors du processus approuvé déclencheront
nos mécanismes d'alerte et de protection, par exemple le blocage de l'adresse
IP de test, une surveillance renforcée de l'application ou la suspension du
compte. Pour éviter toute interruption de service, contactez-nous afin
d'organiser et de faire autoriser vos tests au préalable.
{% endnote %}
