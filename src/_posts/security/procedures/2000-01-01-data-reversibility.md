---
title: Data Reversibility
modified_at: 2026-12-08 00:00:00
---

{% comment %}
Scalingo contracts reference this page's URL. Do not rename or move this page.
{% endcomment %}

- [English version](#english-version)
- [Version française](#version-francaise)

## 🇬🇧 English version {#english-version}

This page describes the documented ways to retrieve data and configuration
before switching from Scalingo to another provider or to an on-premises
infrastructure. Export capabilities depend on the service, plan, region and
architecture. Use the linked API schemas and service guides for details rather
than treating this inventory as a complete description of each API.
It provides information on switching, switching fees and interoperability
under Articles 26, 29 and 30 of the [EU Data Act][data-act].

Scalingo does not charge a switching fee. This does not waive charges for
plans, addons or other services. In particular, retrieving built application
images requires the paid [Scalingo Docker Image addon][docker-image].

### Data Act transparency (Article 28)

#### Infrastructure jurisdictions (Article 28(1)(a))

Scalingo's publicly documented regions are `osc-fr1` and `osc-secnum-fr1`,
both located in Paris, France. For each service deployed in either region,
the infrastructure used to process data is located in France and subject to
French jurisdiction and applicable EU law. See the [Regions page][regions].

#### General measures (Article 28(1)(b))

For the risk that access to or transfer of non-personal data held in the Union
by public authorities could conflict with Union or national law, Scalingo's
public documentation describes these general measures:

- **Data residency**: Scalingo's publicly listed regions are in Paris, France,
  within the European Union. Database backups are duplicated across the three
  availability zones of the region hosting the database. See the
  [Regions page][regions] and [Backup Policies][backup-policies].
- **Technical**: data stored on the platform is encrypted at rest, applications
  are isolated, and network isolation and firewalls restrict access. See the
  [Data Protection][data-protection] and [Network Security][network-security]
  pages.
- **Organizational**: access to platform administration is restricted to
  authorized personnel, reviewed regularly and revoked when no longer needed.
  Third-party access is restricted to authorized personnel, monitored and
  logged, and limited to necessary permissions. See the
  [Operational Security][operational-security] and
  [Third-Party Security][third-party-security] pages.
- **Contractual**: Article 13 of the [GTC][gtc] provides for the
  confidentiality, integrity, availability and traceability of data. It limits
  access to authorized Scalingo personnel and service providers as necessary
  for their duties and requires written confidentiality and security
  obligations.
- **Requests from public authorities**: under Article 32(1) of the
  [EU Data Act][data-act], Scalingo takes all adequate technical,
  organizational and legal measures, including contracts, to prevent
  international access by public authorities and access by third-country
  public authorities to non-personal data held in the Union, and transfer of
  those data, where access or transfer risks conflicting with Union or
  relevant Member State law. Under Article 32(2), a decision or judgment of a
  third-country court, or a decision of a third-country administrative
  authority, requiring access to or transfer of such data is recognized or
  enforceable only if based on an international agreement in force between
  that country and the Union or a Member State.
- **Access without an international agreement**: where no such agreement is
  in force and compliance with a third-country decision risks conflict with
  Union or relevant Member State law, access or transfer is permitted only if
  the Article 32(3) conditions are met: the third-country system requires the
  decision's reasons and proportionality to be set out and the decision to be
  specific; the recipient's reasoned objection is reviewed by a competent
  third-country court; and that court is empowered under that country's law to
  take due account of the provider's relevant legal interests protected by
  Union or Member State law.
- **Minimum data and customer notification**: where the conditions in
  Article 32(2) or (3) are met, only the minimum admissible amount of data is
  provided. The customer is informed of a third-country authority's request
  to access data concerning them before Scalingo complies, except where the
  request serves law-enforcement purposes and for as long as necessary to
  preserve the effectiveness of the law-enforcement activity.

### Managed Application Runtime

Keep your source code in a Git repository that you control. The Scalingo Git
repository is intended for deployment and cloning it is a last-resort recovery
method; it only contains code pushed to that Git repository, not deployments
made through GitHub/GitLab integrations or archives. See the [Git cloning
procedure][git-deploy].

| Data or digital asset | Export method and data structure | Export format | Technical restrictions and limitations |
| --------------------- | -------------------------------- | ------------- | --------------------------------------- |
| Application source code | Clone your own source repository. As a last resort, clone the Scalingo Git repository using the [documented procedure][git-deploy]. | Git repository and history. | The Scalingo Git repository is for deployment, is not an officially supported code-storage feature, and excludes code deployed by other methods. |
| Application settings and environment variables | Retrieve application and environment resources through the [Scalingo API][api] or CLI; see the [environment guide][environment]. The API response schemas describe the fields. | API JSON representation; CLI output. | Environment values can contain secrets. Store exports securely and rotate credentials when needed. |
| Built container images | Download an image for a successful deployment using the [Docker Image addon][docker-image]. | Docker image pulled from the documented registry. | Paid addon; available only in `osc-fr1`; only successful deployments are available. |
| Deployment history and deployment logs | List deployment records and retrieve deployment logs through the [deployments API][deployments] and [deployment logs API][deployment-logs]. | API representations and log output. | Deployment metadata or logs are not a substitute for source code. Image retrieval has the separate addon and region restrictions above. |
| Scaling and autoscaling configuration | Review and recreate the formation using the [scaling guide][scaling] and the [autoscaler guide][autoscaler]. | CLI/dashboard settings or Terraform configuration. | The guides document how to inspect and configure resources; a portable, one-click configuration export is not documented. |
| Domains and certificates | Retrieve domain information through the [domains API][domains] and review the [domain guide][domain-guide]. | API representation for domain configuration. | A certificate/private-key export procedure is not documented. Reconfigure domains and certificates for the target infrastructure; confirm any customer-managed certificate recovery requirements. |
| Alerts, metrics, logs and events | Retrieve events through the [events API][app-events], metrics through the [metrics API][app-metrics], and logs through the [CLI or downloadable log archives][app-logs]. Review alert rules in the dashboard and the [alerts guide][alerts]. | API representations, log output and downloadable archives. | The metrics dashboard shows periods up to 72 hours. Alerts are configured in the dashboard; no alert-configuration export is documented. Application logs are retained for one year; see the [logs guide][app-logs] for access and archive details. |
| Log drains and notifiers | List and recreate log drains with the [CLI procedure][log-drains]. Review notifier and alert settings in the dashboard and [notifier guide][notifiers]. | CLI output and configuration entered in the dashboard or CLI. | A portable bulk export of notifier configuration is not documented. Treat destination URLs and tokens as credentials. |
| Collaborators and permissions | Review collaborators and roles in the dashboard or the [teamwork guide][teamwork]; recreate access on the destination. | Dashboard/API resource representations. | A bulk transfer of user identities or permissions is not documented. |
| Addons and their configuration | List addons with the CLI or [API][api]. Export each addon's data using its engine-specific method below; record configuration separately. | Addon metadata and the format documented for the addon. | Addon configuration and data are not necessarily portable. Availability and backup retrieval vary by addon, plan, region and architecture. |
| Projects and network configuration | Review projects with the [projects guide][projects] and network configuration with the [private networking guide][private-networking]. Recreate them on the target. | CLI/dashboard/API resource representations. | A portable project or network export is not documented. |
| Audit logs | Application events can be retrieved through the [events API][app-events]. Contact [Scalingo Support][support] to confirm whether other audit records are available for your account and request. | Application event API representation; other formats are not documented. | The application event history is not a documented export of all platform or account audit logs. |

The API documentation and schemas are the reference for API fields and
representations. JSON is standardized by [RFC 8259][json-standard]. For
database data, the methods below use engine-native tools and formats; they are
not a single provider-neutral database format.

### Managed Databases

Use the database's native tools where available. To connect from your
workstation, you may need a [database tunnel or configured network access][db-access].
Do not expose a database to the public Internet unless necessary and secured.
Backup download and direct access vary by plan and architecture; consult the
linked guide for the specific addon.

| Data or digital asset | Export method and data structure | Export format | Technical restrictions and limitations |
| --------------------- | -------------------------------- | ------------- | --------------------------------------- |
| PostgreSQL® | Download a managed backup or use `pg_dump`; see the [Shared Resources][postgresql-shared] and [Dedicated Resources][postgresql-dedicated] guides. | Managed backup archive or native `pg_dump` output (plain SQL or another format selected with `pg_dump`). | Managed backups are available on Shared Resources. On Dedicated Resources, logical backups are customer-managed. Network access, plan and architecture affect the method. |
| MySQL® | Download a managed backup or use `mysqldump`; see the [Shared Resources][mysql-shared] and [Dedicated Resources][mysql-dedicated] guides. | Managed backup archive or SQL dump from `mysqldump`. | Managed backups are available on Shared Resources. On Dedicated Resources, logical backups are customer-managed. Network access, plan and architecture affect the method. |
| MongoDB® | Download a managed backup or use [`mongodump`][mongodb-dump]. | BSON dump files/directory produced by `mongodump`; the managed backup format is not specified in the overview. | The documented database tunnel does not support Business replica sets; use the documented alternative network-access method. |
| Redis® OSS (Scalingo for Caching) | Download a managed backup or export with [`redis-cli --rdb`][redis-dump]. | Managed backup archive or an RDB snapshot. | Remote access requires a tunnel or configured network access. With Force TLS enabled, the documented `redis-cli` export method does not work. |
| Valkey® | Export with [`valkey-cli --rdb`][valkey-cli]. | RDB snapshot. | The command requires access to replication commands. Managed backups are described in the [backup policy][backup-policies], but a customer download procedure is not documented; confirm backup retrieval with Support. |
| InfluxDB® | Download a backup from the database dashboard; see the [dump and restore guide][influxdb-dump]. | `.tar.gz` archive containing a native InfluxDB dump. | The documented backup download is for paying plans. A remote workstation dump is not available; restoring on Scalingo requires Support. Follow the guide for engine-version-specific restore steps. |
| OpenSearch® | Export indexes with `elasticdump` or `multielasticdump` ([Shared Resources][opensearch-sr-dump], [Dedicated Resources][opensearch-dr-dump]) from a workstation connected to the database. | Separate JSON exports for index data, mappings and analyzers (and other types supported by the tool). | Managed backups cannot be downloaded and the OpenSearch Snapshot APIs are unavailable. Workstation storage and network access are required. |
| Elasticsearch® | No customer export procedure is documented. Contact Support to confirm an extraction path before relying on this service. | Not documented. | Managed backups cannot be downloaded. Elasticsearch® is deprecated in favor of OpenSearch®. |

The [backup policy][backup-policies] summarizes managed backup mechanisms by
engine and architecture. A managed backup being created does not necessarily
mean that customers can download it.

### Switching procedure

To initiate a formal switching request, contact [Scalingo Support][support]
through the dashboard chat or the contact form. Identify the resources and data
in scope, the intended destination (another provider or an on-premises
infrastructure), your expected schedule, and any authorized third party who
will assist. Support can coordinate with you and, with your authorization,
with that third party to discuss the documented retrieval methods and
constraints. Do not send passwords, API tokens or database credentials in an
email; use the relevant secure access mechanisms.

After the transition, data retrieval and deletion are subject to Article 10 of
the [General Terms and Conditions (GTC)][gtc]. After the contract ends, you can
request the return of your data in writing during the applicable retention
period, as described there. Deleting an application, database or account
voluntarily is not a formal switching request and does not initiate switching
coordination. Export and verify what you need before deleting resources or your
account, as deletion ends self-service access.

### Interoperability and remaining limitations

The documented options include Git, API representations, database-native
formats and Docker images. They do not provide a provider-neutral export for
every application setting, managed service or control-plane resource.
Compatibility can depend on destination product and engine versions. See the
[EU Data Act][data-act] and linked technical references when planning a
transition. The undocumented exports and limitations explicitly marked above
require technical confirmation before a switching plan relies on them.

[gtc]: https://scalingo.com/general-terms-and-conditions
[cgs]: https://scalingo.com/fr/conditions-generales-de-services
[support]: https://scalingo.com/fr/contact
[data-act]: https://eur-lex.europa.eu/eli/reg/2023/2854/oj
[json-standard]: https://www.rfc-editor.org/rfc/rfc8259
[regions]: {% post_url platform/internals/2000-01-01-regions %}
[data-protection]: {% post_url security/overview/2000-01-01-data-protection %}
[operational-security]: {% post_url security/overview/2000-01-01-operational-security %}
[third-party-security]: {% post_url security/overview/2000-01-01-third-parties %}
[network-security]: {% post_url security/overview/2000-01-01-network-security %}
[api]: https://developers.scalingo.com/
[deployments]: https://developers.scalingo.com/deployments
[deployment-logs]: https://developers.scalingo.com/deployments
[app-events]: https://developers.scalingo.com/events.html
[app-metrics]: https://developers.scalingo.com/apps#get-metrics-data-of-an-application
[domains]: https://developers.scalingo.com/domains
[git-deploy]: {% post_url platform/deployment/2000-01-01-deploy-with-git %}
[docker-image]: {% post_url addons/scalingo-docker-image/2000-01-01-start %}
[environment]: {% post_url platform/app/2000-01-01-environment %}
[app-logs]: {% post_url platform/app/2000-01-01-logs %}
[alerts]: {% post_url platform/app/2000-01-01-alerts %}
[notifiers]: {% post_url platform/app/2000-01-01-notifiers %}
[log-drains]: {% post_url platform/app/2000-01-01-log-drain %}
[teamwork]: {% post_url platform/user-management/teamwork/2000-01-01-overview %}
[scaling]: {% post_url platform/app/scaling/2000-01-01-scaling %}
[autoscaler]: {% post_url platform/app/scaling/2000-01-01-scalingo-autoscaler %}
[projects]: {% post_url platform/projects/2000-01-01-overview %}
[private-networking]: {% post_url platform/networking/private/2000-01-01-overview %}
[domain-guide]: {% post_url platform/networking/public/domains/2000-01-01-custom %}
[db-access]: {% post_url platform/databases/2000-01-01-access %}
[backup-policies]: {% post_url databases/about/2000-01-01-backup-policies %}
[postgresql-shared]: {% post_url databases/postgresql/shared-resources/guides/2000-01-01-backing-up %}
[postgresql-dedicated]: {% post_url databases/postgresql/dedicated-resources/guides/2000-01-01-backing-up %}
[mysql-shared]: {% post_url databases/mysql/shared-resources/guides/2000-01-01-backing-up %}
[mysql-dedicated]: {% post_url databases/mysql/dedicated-resources/guides/2000-01-01-backing-up %}
[mongodb-dump]: {% post_url databases/mongodb/2000-01-01-dump-restore %}
[redis-dump]: {% post_url databases/redis/2000-01-01-dump-restore %}
[valkey-cli]: https://valkey.io/topics/cli/#remote-backups-of-rdb-files
[influxdb-dump]: {% post_url databases/influxdb/2000-01-01-dump-restore %}
[opensearch-sr-dump]: {% post_url databases/opensearch/shared-resources/guides/2000-01-01-backing-up %}#dumping-indexes
[opensearch-dr-dump]: {% post_url databases/opensearch/dedicated-resources/guides/2000-01-01-backing-up %}#dumping-indexes

## 🇫🇷 Version française {#version-francaise}

Cette page présente les méthodes documentées pour récupérer vos données et
paramètres avant de changer de fournisseur ou de migrer vers une
infrastructure sur site. Les possibilités d'export dépendent du service, du
plan, de la région et de l'architecture. Consultez les schémas d'API et les
guides liés pour plus de détails; cet inventaire ne remplace pas la
documentation complète des API.
Elle présente les informations relatives au changement de fournisseur, aux
frais associés et à l'interopérabilité prévues aux articles 26, 29 et 30 du
[règlement européen sur les données (Data Act)][data-act].

Scalingo ne facture pas de frais de changement de fournisseur. Cela ne supprime
pas les frais des plans, addons ou autres services. En particulier, le
téléchargement des images d'applications construites nécessite l'addon payant
[Scalingo Docker Image][docker-image].

### Transparence au titre du Data Act (article 28) {#fr-data-act-transparency}

#### Article 28(1)(a) : juridictions {#fr-article-28a-jurisdictions}

Les régions publiquement documentées de Scalingo sont `osc-fr1` et
`osc-secnum-fr1`, toutes deux situées à Paris, en France. Pour chaque service
déployé dans l'une de ces régions, l'infrastructure pour le traitement des
données est située en France et relève de la juridiction française ainsi que
du droit de l'Union applicable. Consultez la page [Régions][regions].

#### Article 28(1)(b) : mesures générales {#fr-article-28b-mesures-generales}

Lorsque l'accès ou le transfert par des autorités publiques de données à
caractère non personnel détenues dans l'Union risque d'être en conflit avec
le droit de l'Union ou le droit national, la documentation publique de
Scalingo décrit les mesures générales suivantes :

- **Localisation des données** : les régions publiques répertoriées par
  Scalingo se trouvent à Paris, en France, dans l'Union européenne. Les
  sauvegardes des bases de données sont dupliquées dans les trois zones de
  disponibilité de la région qui héberge la base. Consultez les pages
  [Régions][regions] et [Politiques de sauvegarde][backup-policies].
- **Techniques** : les données stockées sur la plateforme sont chiffrées au
  repos, les applications sont isolées et l'isolation réseau ainsi que les
  pare-feu limitent les accès. Consultez les pages
  [Protection des données][data-protection] et
  [Sécurité réseau][network-security].
- **Organisationnelles** : l'accès à l'administration de la plateforme est
  réservé au personnel autorisé. Cet accès est régulièrement examiné et
  révoqué lorsqu'il n'est plus nécessaire. L'accès des tiers est limité au
  personnel autorisé, surveillé et journalisé, et limité aux permissions
  nécessaires. Consultez les pages
  [Sécurité opérationnelle][operational-security] et
  [Sécurité des tiers][third-party-security].
- **Contractuelles** : l'article 13 des [CGS][cgs] prévoit la confidentialité,
  l'intégrité, la disponibilité et la traçabilité des données. Il limite
  l'accès au personnel et aux prestataires de Scalingo autorisés, dans la
  mesure nécessaire à leurs fonctions, et exige des engagements écrits de
  confidentialité et de sécurité.
- **Demandes des autorités publiques** : conformément à l'article 32,
  paragraphe 1, du [Data Act][data-act], Scalingo prend toutes les mesures
  techniques, organisationnelles et juridiques adéquates, y compris des
  contrats, afin d'empêcher l'accès international des autorités publiques et
  l'accès des autorités publiques de pays tiers aux données à caractère non
  personnel détenues dans l'Union, ainsi que le transfert de ces données,
  lorsque cet accès ou transfert risque d'être en conflit avec le droit de
  l'Union ou le droit national de l'État membre concerné. En vertu du
  paragraphe 2, une décision ou un jugement d'une juridiction d'un pays tiers,
  ou une décision de son autorité administrative, exigeant l'accès à ces
  données ou leur transfert, n'est reconnu ni rendu exécutoire que s'il est
  fondé sur un accord international en vigueur entre ce pays tiers et l'Union
  ou un État membre.
- **Accès en l'absence d'un accord international** : lorsque le respect d'une
  décision d'un pays tiers risquerait de mettre le destinataire en conflit avec
  le droit de l'Union ou le droit national de l'État membre concerné, l'accès
  ou le transfert n'est autorisé que si les conditions de l'article 32,
  paragraphe 3, sont remplies : le système du pays tiers exige que les motifs
  et la proportionnalité soient exposés et que la décision soit spécifique ;
  l'objection motivée du destinataire est examinée par une juridiction
  compétente du pays tiers ; et cette juridiction est habilitée, en vertu du
  droit de ce pays, à prendre dûment en compte les intérêts juridiques
  concernés du fournisseur protégés par le droit de l'Union ou le droit
  national de l'État membre concerné.
- **Volume minimal et information du client** : lorsque les conditions des
  paragraphes 2 ou 3 de l'article 32 sont remplies, seul le volume minimal de
  données admissible est fourni. Le Client est informé de l'existence d'une
  demande d'accès à des données le concernant émanant d'une autorité d'un
  pays tiers avant que Scalingo y donne suite, sauf si la demande sert des fins
  répressives et aussi longtemps que cela est nécessaire pour préserver
  l'efficacité de l'action répressive.

### Environnement d'exécution applicatif géré {#fr-managed-application-runtime}

Conservez votre code source dans un dépôt Git que vous contrôlez. Le dépôt Git
Scalingo est destiné au déploiement; son clonage est une solution de
récupération de dernier recours. Il ne contient que le code envoyé vers ce
dépôt Git, et non les déploiements effectués via les intégrations GitHub/GitLab
ou des archives. Consultez la [procédure de clonage Git][git-deploy].

| Données ou actifs numériques | Méthode d'export et structure des données | Format d'export | Restrictions et limites techniques |
| ---------------------------- | ----------------------------------------- | --------------- | ----------------------------------- |
| Code source de l'application | Clonez votre propre dépôt. En dernier recours, clonez le dépôt Git Scalingo selon la [procédure documentée][git-deploy]. | Dépôt Git et historique. | Le dépôt Git Scalingo est destiné au déploiement et n'est pas une fonctionnalité de stockage de code officiellement prise en charge. Il ne contient pas le code déployé par d'autres méthodes. |
| Paramètres de l'application et variables d'environnement | Récupérez les ressources application et environnement via l'[API Scalingo][api] ou la CLI; consultez le [guide sur l'environnement][environment]. Les schémas de réponse de l'API décrivent les champs. | Représentation JSON de l'API; sortie de la CLI. | Les variables d'environnement peuvent contenir des secrets. Stockez les exports de manière sécurisée et renouvelez les identifiants si nécessaire. |
| Images de conteneur construites | Téléchargez l'image d'un déploiement réussi avec l'addon [Docker Image][docker-image]. | Image Docker téléchargée depuis le registre documenté. | Addon payant, disponible uniquement dans `osc-fr1`; seules les images des déploiements réussis sont accessibles. |
| Historique des déploiements et journaux de déploiement | Listez les déploiements et récupérez leurs journaux via l'[API des déploiements][deployments] et l'[API des journaux de déploiement][deployment-logs]. | Représentations de l'API et sortie des journaux. | Les métadonnées et journaux de déploiement ne remplacent pas le code source. Le téléchargement des images reste soumis aux restrictions de l'addon et de la région indiquées ci-dessus. |
| Mise à l'échelle manuelle et automatique | Consultez et recréez la configuration des conteneurs avec le [guide de mise à l'échelle][scaling] et le [guide de l'autoscaler][autoscaler]. | Paramètres CLI/dashboard ou configuration Terraform. | Les guides décrivent comment consulter et configurer les ressources; aucun export de configuration portable en un clic n'est documenté. |
| Domaines et certificats | Récupérez les informations sur les domaines via l'[API des domaines][domains] et consultez le [guide des domaines][domain-guide]. | Représentation de l'API pour la configuration des domaines. | Aucune procédure d'export des certificats/clefs privées n'est documentée. Reconfigurez les domaines et certificats sur l'infrastructure cible; confirmez les modalités de récupération des certificats que vous gérez vous-même. |
| Alertes, métriques, journaux et événements | Récupérez les événements via l'[API des événements][app-events], les métriques via l'[API des métriques][app-metrics] et les journaux via la [CLI ou les archives téléchargeables][app-logs]. Consultez les règles d'alerte dans le dashboard et le [guide des alertes][alerts]. | Représentations de l'API, sortie des journaux et archives téléchargeables. | Le dashboard des métriques affiche des périodes allant jusqu'à 72 heures. Les alertes se configurent dans le dashboard; aucun export de leur configuration n'est documenté. Les journaux d'application sont conservés pendant un an; consultez le [guide des journaux][app-logs] pour les modalités d'accès et les archives. |
| Log drains et notifiers | Listez et recréez les log drains avec la [procédure CLI][log-drains]. Consultez la configuration des notifiers et alertes dans le dashboard et le [guide des notifiers][notifiers]. | Sortie CLI et configuration saisie dans le dashboard ou la CLI. | Aucun export groupé portable de la configuration des notifiers n'est documenté. Traitez les URL de destination et les jetons comme des identifiants secrets. |
| Collaborateurs et permissions | Consultez les collaborateurs et leurs rôles dans le dashboard ou le [guide du travail en équipe][teamwork]; recréez les accès sur l'infrastructure cible. | Représentations des ressources dans le dashboard/l'API. | Aucun transfert groupé des identités ou permissions n'est documenté. |
| Addons et leur configuration | Listez les addons avec la CLI ou l'[API][api]. Exportez les données de chaque addon avec la méthode propre au moteur ci-dessous; relevez séparément sa configuration. | Métadonnées de l'addon et format indiqué dans sa documentation. | La configuration et les données des addons ne sont pas nécessairement portables. La disponibilité des sauvegardes et de leur téléchargement dépend de l'addon, du plan, de la région et de l'architecture. |
| Projets et configuration réseau | Consultez les projets avec le [guide des projets][projects] et la configuration réseau avec le [guide des réseaux privés][private-networking]. Recréez-les sur l'infrastructure cible. | Représentations des ressources dans la CLI/le dashboard/l'API. | Aucun export portable des projets ou réseaux n'est documenté. |
| Journaux d'audit | Les événements applicatifs peuvent être récupérés via l'[API des événements][app-events]. Contactez le [support Scalingo][support] pour vérifier si d'autres journaux d'audit sont disponibles pour votre compte et votre demande. | Représentation de l'API des événements applicatifs; les autres formats ne sont pas documentés. | L'historique des événements applicatifs ne constitue pas un export documenté de tous les journaux d'audit de la plateforme ou du compte. |

La documentation et les schémas de l'API font référence pour ses champs et
représentations. JSON est normalisé par la [RFC 8259][json-standard]. Pour les
données des bases, les méthodes ci-dessous utilisent les outils et formats
natifs des moteurs; il n'existe pas ici de format de base de données unique et
indépendant du fournisseur.

### Bases de données gérées {#fr-managed-databases}

Utilisez les outils natifs du moteur lorsque c'est possible. Pour vous
connecter depuis votre poste de travail, vous pouvez avoir besoin d'un
[tunnel de base de données ou d'un accès réseau configuré][db-access].
N'exposez pas une base de données sur Internet sans nécessité et sans
sécurisation. Le téléchargement des sauvegardes et l'accès direct varient
selon le plan et l'architecture; consultez le guide de l'addon concerné.

| Données ou actifs numériques | Méthode d'export et structure des données | Format d'export | Restrictions et limites techniques |
| ---------------------------- | ----------------------------------------- | --------------- | ----------------------------------- |
| PostgreSQL® | Téléchargez une sauvegarde gérée ou utilisez `pg_dump`; consultez les guides [Shared Resources][postgresql-shared] et [Dedicated Resources][postgresql-dedicated]. | Archive de sauvegarde gérée ou sortie native de `pg_dump` (SQL texte ou autre format choisi avec `pg_dump`). | Les sauvegardes gérées sont disponibles sur Shared Resources. Sur Dedicated Resources, les sauvegardes logiques sont gérées par le client. L'accès réseau, le plan et l'architecture influent sur la méthode. |
| MySQL® | Téléchargez une sauvegarde gérée ou utilisez `mysqldump`; consultez les guides [Shared Resources][mysql-shared] et [Dedicated Resources][mysql-dedicated]. | Archive de sauvegarde gérée ou dump SQL produit par `mysqldump`. | Les sauvegardes gérées sont disponibles sur Shared Resources. Sur Dedicated Resources, les sauvegardes logiques sont gérées par le client. L'accès réseau, le plan et l'architecture influent sur la méthode. |
| MongoDB® | Téléchargez une sauvegarde gérée ou utilisez [`mongodump`][mongodb-dump]. | Fichiers/répertoire BSON produits par `mongodump`; le format des sauvegardes gérées n'est pas précisé dans la présentation du service. | Le tunnel de base de données documenté ne prend pas en charge les replica sets des plans Business; utilisez l'autre méthode d'accès réseau documentée. |
| Redis® OSS (Scalingo for Caching) | Téléchargez une sauvegarde gérée ou exportez avec [`redis-cli --rdb`][redis-dump]. | Archive de sauvegarde gérée ou snapshot RDB. | L'accès distant nécessite un tunnel ou un accès réseau configuré. Lorsque Force TLS est activé, la méthode d'export documentée avec `redis-cli` ne fonctionne pas. |
| Valkey® | Exportez avec [`valkey-cli --rdb`][valkey-cli]. | Snapshot RDB. | La commande nécessite l'accès aux commandes de réplication. Les sauvegardes gérées sont décrites dans la [politique de sauvegarde][backup-policies], mais aucune procédure de téléchargement client n'est documentée; confirmez leur récupération auprès du support. |
| InfluxDB® | Téléchargez une sauvegarde depuis le dashboard de la base; consultez le [guide de dump et restauration][influxdb-dump]. | Archive `.tar.gz` contenant un dump natif InfluxDB. | Le téléchargement de sauvegarde documenté concerne les plans payants. Le dump distant depuis un poste de travail n'est pas disponible; une restauration sur Scalingo nécessite le support. Suivez le guide pour les étapes de restauration propres à chaque version du moteur. |
| OpenSearch® | Exportez les index avec `elasticdump` ou `multielasticdump` ([Shared Resources][opensearch-sr-dump], [Dedicated Resources][opensearch-dr-dump]) depuis un poste de travail connecté à la base. | Exports JSON séparés pour les données d'index, les mappings et les analyzers (ainsi que les autres types pris en charge par l'outil). | Les sauvegardes gérées ne peuvent pas être téléchargées et les Snapshot APIs d'OpenSearch ne sont pas disponibles. Un espace de stockage suffisant sur le poste de travail et un accès réseau sont nécessaires. |
| Elasticsearch® | Aucune procédure d'export client n'est documentée. Contactez le support pour confirmer une méthode d'extraction avant de vous appuyer sur ce service. | Non documenté. | Les sauvegardes gérées ne peuvent pas être téléchargées. Elasticsearch® est déprécié au profit d'OpenSearch®. |

La [politique de sauvegarde][backup-policies] récapitule les mécanismes de
sauvegarde gérée par moteur et par architecture. La création d'une sauvegarde
gérée ne signifie pas nécessairement qu'elle peut être téléchargée par le
client.

### Procédure de changement de fournisseur {#fr-switching-procedure}

Pour initier une demande formelle de changement, contactez le
[support Scalingo][support] via le chat du dashboard ou le formulaire de
contact. Précisez les ressources et données concernées, la destination prévue
(un autre fournisseur ou une infrastructure sur site), le calendrier envisagé
et tout tiers autorisé qui vous assistera. Le support peut coordonner avec vous
et, avec votre autorisation, avec ce tiers, afin d'examiner les méthodes de
récupération documentées et leurs limites. N'envoyez pas de mots de passe,
jetons d'API ou identifiants de base de données par e-mail; utilisez les
mécanismes d'accès sécurisés appropriés.

Après la transition, la récupération et la suppression des données sont
soumises à l'article 10 des [Conditions Générales de Services (CGS)][cgs].
Après la fin du contrat, vous pouvez demander par écrit le retour de vos
données pendant la période de conservation applicable, comme décrit dans ces
conditions.
Supprimer volontairement une application, une base de données ou un compte ne
constitue pas une demande formelle de changement et ne déclenche pas la
coordination associée. Exportez et vérifiez les données nécessaires avant de
supprimer des ressources ou votre compte, car la suppression met fin à l'accès
en libre-service.

### Interopérabilité et limites restantes {#fr-interoperability}

Les options documentées comprennent Git, les représentations de l'API, les
formats natifs des bases de données et les images Docker. Elles ne fournissent
pas d'export indépendant du fournisseur pour chaque paramètre d'application,
service géré ou ressource de la plateforme. La compatibilité peut dépendre du
produit cible et des versions des moteurs. Consultez le
[règlement européen sur les données (Data Act)][data-act]
et les références techniques associées lors de la préparation d'une
migration. Les exports non documentés et les limites signalées ci-dessus
doivent être confirmés par les équipes techniques avant de bâtir un plan de
changement dessus.
