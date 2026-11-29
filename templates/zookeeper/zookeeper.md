# ZooKeeper-Templates

Diese Datei beschreibt die vier Jinja2-Templates unter `templates/zookeeper/`, die `install-zookeeper.yml`
auf jedem Host der Gruppe `[zookeeper]` rendert. Zu jeder Einstellung steht, aus welcher Variable sie kommt
und welchen Default das Playbook oder das Template setzt.

## Übersicht

| Template | Zieldatei auf der VM | Inhalt |
| --- | --- | --- |
| `myid.j2` | `<zookeeper_data_dir>/myid` | ID des Hosts im Ensemble |
| `zookeeper_jaas.conf.j2` | `<zookeeper_install_dir>/conf/zookeeper_jaas.conf` | SASL-User, gegen die ZooKeeper eingehende Verbindungen prüft |
| `zookeeper.properties.j2` | `<zookeeper_install_dir>/conf/zoo.cfg` | Server-Konfiguration mit Ports, TLS, SASL und Ensemble-Liste |
| `zookeeper.service.j2` | `~/.config/systemd/user/zookeeper.service` des Service-Users | systemd User-Unit |

Alle Dateien gehören dem Service-User (`zookeeper_service_user`, Default `ansible_user`). Ändert sich eine
davon, startet der Handler „ZooKeeper neu starten“ den Service neu. `zookeeper_jaas.conf` rendert das
Playbook nur bei `zookeeper_sasl_enabled: true` und mit `no_log: true`, damit die Passwörter nicht im
Ansible-Output erscheinen.

## `myid.j2`

Das Template enthält nur `{{ zookeeper_id }}`. Die Variable ist eine Pflicht-Host-Variable in
`inventory/<env>/hosts.ini`. Fehlt sie, bricht das Playbook mit einem `assert` ab. Dieselbe ID erscheint in
`zoo.cfg` als `server.<zookeeper_id>`.

## `zookeeper_jaas.conf.j2`

Die Datei enthält einen `Server`-Block mit `org.apache.zookeeper.server.auth.DigestLoginModule`
(SASL/DIGEST-MD5). Für jeden Eintrag im Dict `zookeeper_sasl_users` schreibt das Template eine Zeile
`user_<name>="<passwort>"`.

Das Playbook baut `zookeeper_sasl_users` aus genau einem Eintrag zusammen:
`zookeeper_kafka_sasl_username` (Default `kafka`) mit dem Passwort `zookeeper_kafka_sasl_password`. Mit
diesem User meldet sich der Kafka-Broker über den `Client`-Block seiner `kafka_server_jaas.conf` an
(siehe [templates/kafka/kafka.md](../kafka/kafka.md)).

## `zookeeper.properties.j2` (wird zu `zoo.cfg`)

### Grundeinstellungen

| Einstellung | Variable | Default |
| --- | --- | --- |
| `tickTime` | `zookeeper_tick_time` | `2000` |
| `initLimit` | `zookeeper_init_limit` | `10` |
| `syncLimit` | `zookeeper_sync_limit` | `5` |
| `dataDir` | `zookeeper_data_dir` | `<zookeeper_install_dir>/data` |
| `clientPort` | `zookeeper_client_port` | `2181` |

`clientPort` steht immer in der Datei, auch wenn TLS aktiv ist. Die Defaults für `tickTime`, `initLimit`
und `syncLimit` stehen nur im Template, die Inventories setzen diese Variablen nicht.

### TLS (nur bei `zookeeper_tls_enabled: true`)

| Einstellung | Variable | Default |
| --- | --- | --- |
| `secureClientPort` | `zookeeper_secure_client_port` | `2182` |
| `serverCnxnFactory` | fest | `org.apache.zookeeper.server.NettyServerCnxnFactory` |
| `ssl.keyStore.location` | `zookeeper_ssl_keystore_location` | kein Default |
| `ssl.keyStore.password` | `zookeeper_ssl_keystore_password` | kein Default |
| `ssl.trustStore.location` | `zookeeper_ssl_truststore_location` | kein Default |
| `ssl.trustStore.password` | `zookeeper_ssl_truststore_password` | kein Default |
| `ssl.clientAuth` | `zookeeper_ssl_client_auth` | `need` |

Keystore und Truststore müssen bereits auf der VM liegen, die Playbooks erzeugen oder verteilen sie nicht.
Die Inventories setzen die Pfade auf `/etc/zookeeper/ssl/zookeeper.keystore.jks` und
`/etc/zookeeper/ssl/zookeeper.truststore.jks`. Bei aktivem TLS wartet der Health-Check des Playbooks auf
`secureClientPort`, sonst auf `clientPort`.

### SASL (nur bei `zookeeper_sasl_enabled: true`)

| Einstellung | Wert |
| --- | --- |
| `authProvider.1` | `org.apache.zookeeper.server.auth.SASLAuthenticationProvider` |
| `requireClientAuthScheme` | `sasl` |
| `jaasLoginRenew` | `3600000` |

Alle drei Werte sind fest im Template. Den Pfad zur JAAS-Datei übergibt die User-Unit per
`SERVER_JVMFLAGS`.

### Ensemble

Für jeden Host der Gruppe `[zookeeper]` schreibt das Template eine Zeile
`server.<zookeeper_id>=<ansible_host oder Inventory-Name>:2888:3888`. Die Ports 2888 (Quorum) und 3888
(Leader-Wahl) sind fest im Template und lassen sich nicht über Variablen ändern.

### Autopurge

`autopurge.snapRetainCount=5` und `autopurge.purgeInterval=24` sind fest im Template.

## `zookeeper.service.j2`

Die User-Unit startet ZooKeeper im Vordergrund mit
`<zookeeper_install_dir>/bin/zkServer.sh start-foreground <zookeeper_install_dir>/conf/zoo.cfg`.

| Einstellung | Wert |
| --- | --- |
| `Description` | `Apache ZooKeeper (<env_name>)` |
| `After`, `Wants` | `network-online.target` |
| `Environment=JAVA_HOME` | `zookeeper_java_home`, Default `/usr/lib/jvm/jre-17-openjdk` |
| `Environment=SERVER_JVMFLAGS` | `-Djava.security.auth.login.config=<pfad zur zookeeper_jaas.conf>`, nur bei `zookeeper_sasl_enabled: true` |
| `WorkingDirectory` | `zookeeper_install_dir` |
| `Restart`, `RestartSec` | `on-failure`, 5 Sekunden |
| `TimeoutStopSec` | 60 Sekunden |
| `WantedBy` | `default.target` |

Die Unit hat kein `ExecStop`. Damit sie ohne aktive Login-Session und nach einem Reboot startet, aktiviert
das Playbook vorher `loginctl enable-linger` für den Service-User.

## Weitere Variablen aus `install-zookeeper.yml`

Diese Variablen nutzen die Templates nicht direkt, sie steuern aber Download, Pfade und Health-Check:

| Variable | Default | Bedeutung |
| --- | --- | --- |
| `zookeeper_version` | `3.9.2` | Version, erscheint in der Fehlermeldung bei fehlender Mirror-URL |
| `zookeeper_mirror_url` | leer, Pflicht | URL zu `apache-zookeeper-<version>-bin.tar.gz` auf dem Nexus/Artifactory-Mirror |
| `zookeeper_install_dir` | `/opt/zookeeper` | Ziel für das entpackte Archiv (`--strip-components=1`) |
| `zookeeper_health_check_timeout` | `60` | Sekunden, die der Health-Check auf den Client-Port wartet |

`env_name` kommt aus `inventory/<env>/group_vars/all.yml` und erscheint im Kopf von `zoo.cfg` und in der
Unit-Beschreibung. Die Variablen je Stufe beschreibt [inventory/inventory.md](../../inventory/inventory.md).
