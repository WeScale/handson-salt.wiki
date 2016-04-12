# SaltStack Hands on

# Introduction

Pour ce Hands on, nous allons gérer une infrastructure avec SaltStack. Notre but est de déployer de façon automatisé une stack web complète. 

* Salt master - pour orchestrer notre infrastructure
* HAProxy - pour répartir la charge
* Tomcat x2 - pour héberger l'application click count
* Redis - pour la base de données

[[salt-infra.png|alt=infrastructure]]

Dans la suite de ce document, nous ferons référence aux machines par leur nom:

* teamX-master.gcp.wescale.fr: notre master accessible en ssh
* teamX-redis: instance redis de l'équipe
* teamX-haproxy: instance haproxy de l'équipe
* teamX-tomcatN x2: instances tomcat de l'équipe

# Exercice 1: Connectez vous

Récupérez la clef ssh <https://github.com/WeScale/handson-salt/raw/master/infrastructure/salt-handson.gpg>, décriptez là ensuite avec gpg et la pass phrase indiquée.

```shell
$ gpg -d salt-handson.gpg
```

Vous pouvez maintenant vous connecter en ssh:

```shell
$ ssh -i salt-handson wescale@teamX-master.gcp.wescale.fr
```

> Attention pensez à remplacer le X par le numéro de l'équipe qui vous a été assignée.

Pour faciliter l'accès en ssh aux autres machines de l'équipe vous pouvez configurer le forwarding d'agent ssh.
Ajoutez dans votre fichier `~/.ssh/config`

```
Host teamX-master.gcp.wescale.fr
   ForwardAgent yes
   User wescale
```

Ajoutez ensuite la clef à votre agent ssh:

```shell
$ ssh-add salt-handson
```

Vous pouvez maintenant vous connecter en ssh:

```shell
$ ssh teamX-master.gcp.wescale.fr
```

Le team master est votre machine de rebond sur l'infrastructure.

# Exercice 2: Faire connaissance avec Salt

Salt propose entre autre chose une architecture master - minion. Les minions sont ciblés par défaut avec leur id en glob pattern. 
Vérifiez la disponibilité de vos minion:

```shell
$ sudo salt '*' test.ping
```

Chacune des instances de votre infrastructure doit répondre au ping. Ping est une fonction du module test.
Pour découvrir les possibilités des modules et fonctions salt vous pouvez toujours interroger la documentation <https://docs.saltstack.com/en/latest/>.
Le module sys est votre ami:

```shell
$ sudo salt '*redis' sys.doc
````

Ce module vous aidera à trouver la fonction dont vous avez besoin et sa documentation <https://docs.saltstack.com/en/latest/ref/modules/all/salt.modules.sysmod.html>.

Essayez maintenant de pinger les minions séparément en jouant avec le glob pattern.

Salt communique avec les minions via 0MQ en chiffrant les données, les minions doivent-être autorisés par le master pour pouvoir prendre part au cluster. 
Vérifiez les minions autorisés en lançant la commande salt-key.

```shell
$ sudo salt-key
```

# Exercice 3: Les grains

Chaque minion possède des grains qui lui sont propres. Ils peuvent être utilisés comme source pour cibler les minions ou dans les states que nous verrons dans un autre exercice. 
Il s'agit de ressources statiques spécifiquement liés au minion présentées sous la forme d'un dictionnaire yaml. 

Regardez les grains de vos minions:

```shell
$ sudo salt 'teamX-*' grains.items
```

Tentez maintenant de récupérer l'OS de vos minion:


```shell
$ sudo salt 'teamX-*' grains.item ...
```

Tentez maintenant de travailler sur les minions ayant le rôle clickcount.

```shell
$ sudo salt  -G 'roles:clickcount' test.ping
```

Nous pouvons injecter des grains personnalisé sur les minions pour les personnaliser. 
Regardez les grains personnalisés de vos minions.

```shell
$ sudo salt 'team*' cmd.run 'cat /etc/salt/grains'
```

## Exercice 4: Les pillars

Les pillars sont des données dynamiques stockées sur le master et distribuées aux minions lors des exécutions. Ils sont distribués aux seuls minions ciblés. On les utilise pour stocker:

* Des données sensibles comme les mots de passes à configurer
* Les variables de configurations à utiliser pour le provisionning
* Certaines variables de configuration des minions eux même

Récupérer la branche exercice/4:

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/4 force=True
```

> Nous avons utilisé la commande `salt-call` pour executer une commande salt en local de notre minion.

Interrogez les pillars de vos minions:

```shell
$ sudo salt 'team*' pillar.items
```

Pour ajouter des pillars dans le master vous devez compléter le fichier `top.sls` qui définit le chargement des pillars. 
Editez le fichier `/srv/salt/pillar/top.sls` pour y ajouter:

```yaml
base:
  '*':
     - commons
```

Tous les minions de l'environnement `base` vont maintenant récupérer le contenu du pillar `commons`. Ajoutez des données `yaml` dans le pillar `commons` (/srv/salt/pillar/commons/init.sls). 

Vérifiez que ces données sont bien disponibles sur les minions: 

```shell
$ sudo salt 'team*' pillar.items
```

Nous pouvons aussi fournir des pillars à l'exécution de salt: 

```shell
$ sudo salt 'team*' pillar.items pillar='{"foo": "bar"}'
```

### Documentation

* <https://docs.saltstack.com/en/latest/topics/tutorials/pillar.html>

## Exercice 5: Les states

Pour provisionner les systèmes, salt repose sur des fichiers de states. Ces states sont applicables sur des minions ciblés. Les states sont des wrappers construits autour des modules, ils garantissent l'application d'un état au système. 

Récupérez les sources de l'exercice: 

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/5 force=True
```

Pour cet exemple nous souhaitons pouvoir installer des paquets qui doivent-être disponibles sur l'ensemble de nos instances. Nous allons créer un sls commons qui se chargera de l'installation. 

Editez le fichier `/srv/salt/states/commons/init.sls` pour ajouter l'installation du paquet wget.

```yaml
wget:
    pkg.installed
```

Appliquez ensuite ce state à vos minions:

```shell
$ sudo salt 'team*' state.sls commons
```

Nous souhaitons pouvoir installer plusieurs paquets de base sur l'ensemble de nos instances et rendre ces installations facilement configurable. Nous allons donc utiliser le pillar commons pour décrire la liste des package à installer. 

Editez le fichier `/srv/salt/pillar/commons/init.sls`:

```yaml
default_packages:
    - git
    - wget
    - policycoreutils-python
```

Avec ce pillar nous définissons une liste de paquets à installer par défaut. Il faut modifier le fichier de states pour prendre en compte cette modification en utilisant le templating jinja.

Editez le fichier `/srv/salt/states/commons/init.sls`:

```yaml
default_packages:
    pkg.installed:
        - pkgs: {{ pillar.get('default_packages', []) }}
```

Appliquez ce state sur vos minion pour installer git et wget. 

> Pour vérifier la syntaxe de votre state, vous pouvez ajouter le paramètre `test=True` à votre state.sls.

### Documentation

* <https://docs.saltstack.com/en/latest/topics/tutorials/starting_states.html>
* <https://docs.saltstack.com/en/latest/ref/states/all/salt.states.pkg.html>
* <https://docs.saltstack.com/en/latest/topics/tutorials/states_pt3.html>

## Exercice 6: Le highstate et redis

Salt permet d'exécuter des states séparément, mais il est bien sûr possible d'organiser l'ensemble pour appliquer plusieurs fichiers de states à un même minion. Tout comme pour les pillars, il faut alors fournir un fichier `top.sls` qui indiquer le ou les fichiers à appliquer.

Pour installer redis nous allons utiliser le grain roles et inclure les commons. 

Récupérez les sources de l'exercice: 

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/6 force=True
```

Visualisez le fichier `/srv/salt/states/top.sls`:

```yaml
{%- set roles = grains['roles'] -%}

base:
  '*':
     - commons
{% if 'redis' in roles  %}
     - redis
{% endif %}
```

Appliquez le highstate sur vos minions pour installer les commons:

```shell
$ sudo salt 'team*' state.highstate 
```

Appliquez la même contenu au `top.sls` des pillars pour inclure les pillar redis.
Il faut maintenant corriger les fichiers de states redis:
* init.sls - Décommentez les parties entre `{# ... #}` et ajouter la directive `watch` sur le démarrage du service 
* map.jinja - Ajoutez un bind par défaut sur localhost
* redis.conf - Remplacez les XX par du templating jinja

Dans le pillar redis pensez aussi à ajouter le bind sur '0.0.0.0' par exemple.

> Les states sont exécutés en parallèle, pour les ordonner, on peut utiliser les `requisites` qui permettent d'indiquer qu'un states doit-être dépend d'un autre (`require`, `watch`, `prereq`, `onchanges`, `use`, `onfail`).

### Documentation

* <https://docs.saltstack.com/en/latest/ref/states/requisites.html>
* <https://docs.saltstack.com/en/latest/topics/tutorials/states_pt2.html>

## Exercice 7: Java, Tomcat, clickcount

Dans cet exercice nous allons réaliser les states permettant de configurer les instances tomcat de notre infrastructure. 
Pour faciliter la démarche, nous la découperons en 3 étapes:

* Java - installation et configuration du jdk
* Tomcat - installation et configuration de Tomcat 8
* Clickcount - installation de l'application clickcount

Récupérez les sources de l'exercice: 

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/7 force=True
```

### Java

Complétez le state java en suivant les commentaires fournis dans le fichier de state.

Pour appliquer le state vous pouvez lancer:

```shell
$ sudo salt '*tomcat*' state.sls java8 
```

> N'oubliez pas la syntaxe de test et reportez vous à la documentation.

#### Tips
* `unless` permet de conditionner l'execution d'un cmd.run et `test -d fichier` fail si le fichier n'existe pas.
* La source du fichier de config `/etc/profile.d/java.sh` est dans `salt://java8/files/java.sh`
* Pour passer une variable au template jinja, vous pouvez utiliser `context: { variable: 'valeur'}` dans un `file.managed`


#### Documentation

* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.file.html#salt.states.file.directory
* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.cmd.html#salt.states.cmd.run
* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.file.html#salt.states.file.managed

### Tomcat

Editez le state tomcat et complétez le en suivant les commentaires.

* map.jinja - paramètres par défaut de Tomcat
* init.sls - State d'installation de Tomcat 
* server.xml - Définissez les ports et timeout à la place de 'XX'
* tomcat.service - Ajoutez les catalinat_opts depuis les settings

Pour appliquer le state vous pouvez lancer:

```shell
$ sudo salt '*tomcat*' state.sls tomcat 
```

Pensez à définir le pillar pour tomcat `/srv/salt/pillar/tomcat/init.sls`:

```yaml
tomcat:
  shutdown_port: 8005
  http_port: 8080
  http_timeout: 2000
  version: '8.0.23'
```
#### Tips
 
Gardez un oeil sur le fichier map.jinja, les solutions sont toujours disponibles dans la branche master.

Pour la création d'un utilisateur vous pouvez utiliser:
```yaml
user.present:
  - user: login
  - group: group_name
  - shell: /bin/bash
  - home: /home/login
```

Pour modifier les droits d'un répertoire en mode récursif avec `file.directory`, vous pouvez utiliser la clé `- recurse: True`.

La génération d'un fichier peut-être faite via : 
```yaml 
/etc/systemd/system/fichier.service:
  file.managed:
    - user: root
    - group: root
    - template: jinja
    - source: salt://directory/files/fichier.service
```


#### Documentation

* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.user.html
* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.file.html#salt.states.file.directory
* https://docs.saltstack.com/en/latest/ref/states/all/salt.states.file.html#salt.states.file.managed

### Clickcount

L'application clickcount compte des cliques et les persiste dans Redis. Elle se configure via des properties system java et s'installe sous la forme d'un war. Vos instances tomcat ont le role `clickcount` ce state doit donc faire parti du highstate pour les tomcat.

Editez le state clickcount et complétez le en suivant les commentaires.

* setenv.sh - ajout de propertie system à la JVM
* init.sls - installation et configuration
* map.jinja - paramètres par défaut
* pillar clickcount - définition des variables de configuration

Pour appliquer le state vous pouvez lancer:

```shell
$ sudo salt '*tomcat*' state.sls clickcount 
```

Pensez aussi à ajouter le role `clickcount` dans les top files (pillars et states).

Pour finir appliquez le highstate sur les minion tomcat.

> Pour confirmer le bon fonctionnement de l'application vous pouvez utiliser curl ou wget
> `curl http://teamX-tomcatY:8080/` doit vous afficher la page clickount.
> utilisez un tunnel ssh pour afficher la page dans votre navigateur '-L8080:teamX-tomcatY:8080' 

## Exercice 8: HAProxy

Dans cet exercice nous allons réaliser les states permettant de configurer l'instance haproxy de notre infrastructure. 


Récupérez les sources de l'exercice: 

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/8 force=True
```

Pour éviter d'ajouter un nouveau `if` dans les top.sls (pillar et state), nous allons commencer par utiliser une boucle jinja sur les rôles. Chaque rôle se verra donc appliquer le state et pillar éponymes. 

Editez les fichiers top.sls et complétez les en suivant les directives en commentaire.
Pour tester vous pouvez consulter les pillars `pillar.items` de vos minions et utiliser la fonction `state.show_highstate`.

Editez le state haproxy et complétez le en suivant les commentaires.

* init.sls
* haproxy.cfg - Template du fichier de configuration
* pillar - Définissez la liste de backends à déclarer dans haproxy

Pour tester vous pouvez lancer:

```shell
$ sudo salt '*haproxy' state.sls haproxy 
```

Lorsque le résultat est satisfaisant appliquez le highstate. 

> Pour vérifier le bon fonctionnement du loadbalancer, vous pouvez utiliser curl ou wget. 
> `curl http://teamX-haproxy/` doit vous afficher la page clickount et non une `503 HTTP`
> utilisez un tunnel ssh pour afficher la page dans votre navigateur '-L8080:teamX-haproxy:8080' 


## Exercice 9: Salt mine

Pour lister les tomcats dans haproxy nous avons utilisé des configurations en dure. Le service est rendu mais ce n'est pas parfaitement adapté à une infrastructure automatisée et scalable.
La mine Salt permet de récupérer des informations provenant d'autres minions lors de l'application des states. 

Nous allons donc utiliser la mine pour récupérer la liste des IP de tomcat à déclarer dans haproxy et l'adresse du serveur redis pour les tomcats. 


Récupérez les sources de l'exercice: 

```shell
$ sudo salt-call --local git.checkout /srv/salt origin/exercice/9 force=True
```

Commencez par créer le pillar `/srv/salt/pillar/mine.sls` pour activer la mine : 

```yaml
mine_functions:
  test.ping: []
  network.ip_addrs:
    interface: eth0
    cidr: '10.0.0.0/8'
```

Incluez ce pillar dans le `top.sls` des pillar pour que tout les minions en héritent.

Pour vérifier le bon fonctionnement de la mine, interrogez la:

```shell
$ sudo salt '*' mine.get '*' network.ip_addrs
```

> Vous pouvez utiliser `salt '*' saltutil.refresh_pillar` de façon à rafraichir les pillar sur les minions et `salt '*' mine.update clear=True` pour rafraichir la mine.

Intégrez la mine dans le template de configuration haproxy.cfg en suivant les commentaires. 

Appliquez le highstate pour valider la configuration. 

### Documentation

* <https://docs.saltstack.com/en/latest/topics/mine/>
* <https://docs.saltstack.com/en/latest/ref/modules/all/salt.modules.mine.html>

## Exercice 10: Reactor 

Salt utilise des évènements pour assurer l'exécution des jobs et autres commandes. Le reactor permet de définir des fichiers sls à invoquer depuis le master en réponse à un évènement. Dans notre cas, nous souhaitons que lors de l'arrivée d'un nouveau minion portant le rôle 'clickcount', il se voit appliqué son highstate et que le pool haproxy soit rafraichit. 

Pour faciliter le traitement nous avons définis un évènement spécifique levé par le minion à la fin de son script de bootstrap. 

```shell
salt-call event.send 'minion/bootstrap/done' data="{\"id\": \"${HOSTNAME}\"}" with_grains="roles"
```

Nous levons donc un évènement 'minion/bootstrap/done' avec son id et le grain contenant les roles du dit minion.

Créez un fichier de configuration du master pour définir le reactor dans `/etc/salt/master.d/reactor.conf`:

```yaml

reactor:                            # Master config section "reactor"
  - 'minion/bootstrap/done':        # Match tag "minion/bootstrap/done"
    - salt://reactor/register_minion.sls        # Things to do when a minion starts
```

Regardez le contenu du fichier `/srv/salt/states/reactor/register_minion.sls`:

```yaml
{% if '-tomcat' in data['id'] and 'clickcount' in data['grains']['roles'] %}
tomcat_highstate_run:
  local.state.highstate:
    - tgt: data[id]

haproxy_highstate:
  local.state.highstate:
    - tgt: 'roles:haproxy'
    - expr_form: grain
{% endif %}
```

Ce fichier applique le highstate au minion dont l'id est fourni dans les data et ajoute l'application d'un highstate sur le minion haproxy pour ajouter via la mine le nouveau tomcat.

### Documentation

* https://docs.saltstack.com/en/latest/topics/reactor/index.html
* https://docs.saltstack.com/en/latest/topics/event/index.html#firing-events
* https://docs.saltstack.com/en/latest/ref/modules/all/salt.modules.event.html#salt.modules.event.send

