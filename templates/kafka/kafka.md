# Kafka-Templates

Diese Datei beschreibt die drei Jinja2-Templates unter `templates/kafka/`, die `install-kafka.yml` auf jedem
Host der Gruppe `[kafka]` rendert. Zu jeder Einstellung steht, aus welcher Variable sie kommt und welchen
Default das Playbook oder das Template setzt.

## Übersicht

| Template | Zieldatei auf der VM | Inhalt |
| --- | --- | --- |
| `server.properties.j2` | `<kafka_install_dir>/config/server.properties` | Broker-Konfiguration mit Listener, TLS, SASL, ZooKeeper und Storage |
| `kafka_server_jaas.conf.j2` | `<kafka_install_dir>/config/kafka_server_jaas.conf` | SASL-User des Brokers und Login gegen ZooKeeper |
| `kafka.service.j2` | `~/.config/systemd/user/kafka.service` des Service-Users | systemd User-Unit |

Alle Dateien gehören dem Service-User (`kafka_service_user`, Default `ansible_user`). Ändert sich eine
davon, startet der Handler „Kafka neu starten“ den Service neu. `kafka_server_jaas.conf` rendert das
Playbook mit `no_log: true`, damit die Passwörter nicht im Ansible-Output erscheinen.

## `server.properties.j2`

### Broker und Listener

| Einstellung | Wert oder Variable | Default |
| --- | --- | --- |
| `broker.id` | `kafka_broker_id` | Pflicht-Host-Variable in `hosts.ini` |
| `listeners` | `SASL_SSL://0.0.0.0:<kafka_listener_port>` | Port `9093` |
| `advertised.listeners` | `SASL_SSL://<ansible_host oder Inventory-Name>:<kafka_listener_port>` | |
| `listener.security.protocol.map` | fest `SASL_SSL:SASL_SSL` | |
| `inter.broker.listener.name` | fest `SASL_SSL` | |
| `security.inter.broker.protocol` | fest `SASL_SSL` | |

Der Broker hat nur einen Listener, und der verlangt TLS und SASL. Auch die Kommunikation zwischen den
Brokern läuft darüber. Der Health-Check des Playbooks wartet auf `kafka_listener_port`.

### SASL

| Einstellung | Variable | Default |
| --- | --- | --- |
| `sasl.enabled.mechanisms` | `kafka_sasl_mechanism` | `PLAIN` |
| `sasl.mechanism.inter.broker.protocol` | `kafka_sasl_mechanism` | `PLAIN` |
| `super.users` | `kafka_super_users` | `User:<kafka_inter_broker_username>` |

Die Inventories setzen `kafka_super_users: "User:admin"` und `kafka_inter_broker_username: admin`.

### TLS

| Einstellung | Variable | Default |
| --- | --- | --- |
| `ssl.keystore.location` | `kafka_ssl_keystore_location` | kein Default |
| `ssl.keystore.password` | `kafka_ssl_keystore_password` | kein Default |
| `ssl.key.password` | `kafka_ssl_key_password` | kein Default |
| `ssl.truststore.location` | `kafka_ssl_truststore_location` | kein Default |
| `ssl.truststore.password` | `kafka_ssl_truststore_password` | kein Default |
| `ssl.client.auth` | `kafka_ssl_client_auth` | kein Default, die Inventories setzen `required` |
| `ssl.endpoint.identification.algorithm` | `kafka_ssl_endpoint_identification_algorithm` | `HTTPS` |

Keystore und Truststore müssen bereits auf der VM liegen, die Playbooks erzeugen oder verteilen sie nicht.
Die Inventories setzen die Pfade auf `/etc/kafka/ssl/kafka.keystore.jks` und
`/etc/kafka/ssl/kafka.truststore.jks`.

### ZooKeeper

| Einstellung | Wert oder Variable | Default |
| --- | --- | --- |
| `zookeeper.connect` | `kafka_zookeeper_connect`, vom Playbook berechnet | |
| `zookeeper.session.timeout.ms` | fest | `18000` |
| `zookeeper.set.acl` | `zookeeper_sasl_enabled` (als `true` oder `false`) | `true` |

`install-kafka.yml` baut `kafka_zookeeper_connect` aus allen Hosts der Gruppe `[zookeeper]`. Jeder Eintrag
besteht aus `ansible_host` (oder dem Inventory-Namen) und dem Port. Bei `zookeeper_tls_enabled: true` ist
das `zookeeper_secure_client_port` (Default `2182`), sonst `zookeeper_client_port` (Default `2181`). Ans Ende
hängt das Playbook den Chroot `kafka_zookeeper_chroot` (Default `/kafka`). Mit dem Chroot können sich
mehrere Kafka-Cluster ein ZooKeeper-Ensemble teilen. Ein Beispiel für drei ZooKeeper-Hosts mit TLS:

```text
zk01.prod.example.local:2182,zk02.prod.example.local:2182,zk03.prod.example.local:2182/kafka
```

Laut Kommentar in `install-kafka.yml` müssen `zookeeper_client_port`, `zookeeper_secure_client_port`,
`zookeeper_tls_enabled` und `zookeeper_sasl_enabled` zu den Werten in `install-zookeeper.yml` passen.
`group_vars/all.yml` gilt für beide Gruppen, ein dort gesetzter Wert landet also in beiden Playbooks. Die
Inventories setzen dort `zookeeper_tls_enabled` und `zookeeper_sasl_enabled`, die Ports bleiben auf den
Defaults.

### Storage und Replikation

| Einstellung | Variable | Default im Template |
| --- | --- | --- |
| `log.dirs` | `kafka_log_dirs`, sonst `kafka_data_dir` | `<kafka_install_dir>/data` |
| `num.partitions` | `kafka_num_partitions` | `6` |
| `default.replication.factor` | `kafka_default_replication_factor` | `3` |
| `min.insync.replicas` | `kafka_min_insync_replicas` | `2` |
| `log.retention.hours` | `kafka_log_retention_hours` | `168` |
| `offsets.topic.replication.factor` | `kafka_offsets_topic_replication_factor` | Wert von `default.replication.factor` |
| `transaction.state.log.replication.factor` | `kafka_transaction_state_log_replication_factor` | Wert von `default.replication.factor` |
| `transaction.state.log.min.isr` | `kafka_transaction_state_log_min_isr` | Wert von `min.insync.replicas` |

Die Stufen `test` und `entw` haben nur einen Broker und setzen deshalb Replikationsfaktor und
`min.insync.replicas` auf 1. Die Werte je Stufe stehen in [inventory/inventory.md](../../inventory/inventory.md).

### Threads und I/O

Diese Werte sind fest im Template:

| Einstellung | Wert |
| --- | --- |
| `num.network.threads` | `3` |
| `num.io.threads` | `8` |
| `socket.send.buffer.bytes` | `102400` |
| `socket.receive.buffer.bytes` | `102400` |
| `socket.request.max.bytes` | `104857600` |
| `num.recovery.threads.per.data.dir` | `1` |
| `group.initial.rebalance.delay.ms` | `0` |

## `kafka_server_jaas.conf.j2`

Die Datei enthält bis zu drei JAAS-Blöcke:

| Block | Login-Modul | Zweck |
| --- | --- | --- |
| `KafkaServer` | `PlainLoginModule` | Server-Seite des Listeners. `username` und `password` sind der Inter-Broker-User. Dazu kommt je eine Zeile `user_<name>="<passwort>"` für den Inter-Broker-User und für jeden Eintrag in `kafka_jaas_users`. |
| `KafkaClient` | `PlainLoginModule` | Login für Kafka-Bordmittel wie `kafka-topics.sh` auf dem Host, wenn `--command-config` keine eigene Datei angibt. Nutzt ebenfalls den Inter-Broker-User. |
| `Client` | `DigestLoginModule` | Login des Brokers am ZooKeeper-Ensemble mit `zookeeper_kafka_sasl_username` und `zookeeper_kafka_sasl_password`. Nur bei `zookeeper_sasl_enabled: true`. |

Die Variablen dazu:

| Variable | Bedeutung |
| --- | --- |
| `kafka_inter_broker_username`, `kafka_inter_broker_password` | Inter-Broker-User, in den Inventories `admin` |
| `kafka_jaas_users` | Dict weiterer SASL-User (Name zu Passwort), in den Inventories `monitoring` und `client` |
| `zookeeper_kafka_sasl_username`, `zookeeper_kafka_sasl_password` | User für ZooKeeper, muss zum `Server`-Block in `zookeeper_jaas.conf` passen (siehe [templates/zookeeper/zookeeper.md](../zookeeper/zookeeper.md)) |

Alle Passwörter stehen in den Inventories als `"CHANGE-ME"`. Wie man die echten Werte mit `ansible-vault`
verschlüsselt, beschreibt [vault.md](../../vault.md).

## `kafka.service.j2`

Die User-Unit startet den Broker mit
`<kafka_install_dir>/bin/kafka-server-start.sh <kafka_install_dir>/config/server.properties` und stoppt ihn
mit `kafka-server-stop.sh`.

| Einstellung | Wert |
| --- | --- |
| `Description` | `Apache Kafka Broker (<env_name>)` |
| `After`, `Wants` | `network-online.target` |
| `Environment=JAVA_HOME` | `kafka_java_home`, Default `/usr/lib/jvm/jre-17-openjdk` |
| `Environment=KAFKA_HEAP_OPTS` | `kafka_heap_opts`, Default `-Xms1g -Xmx1g` |
| `Environment=KAFKA_OPTS` | `-Djava.security.auth.login.config=<pfad zur kafka_server_jaas.conf>` |
| `WorkingDirectory` | `kafka_install_dir` |
| `Restart`, `RestartSec` | `on-failure`, 5 Sekunden |
| `TimeoutStopSec` | 60 Sekunden |
| `WantedBy` | `default.target` |

Damit die Unit ohne aktive Login-Session und nach einem Reboot startet, aktiviert das Playbook vorher
`loginctl enable-linger` für den Service-User.

## Weitere Variablen aus `install-kafka.yml`

Diese Variablen nutzen die Templates nicht direkt, sie steuern aber Download, Pfade und Health-Check:

| Variable | Default | Bedeutung |
| --- | --- | --- |
| `kafka_version` | `3.7.2` | Kafka-Version |
| `kafka_scala_version` | `2.13` | Scala-Version im Archivnamen `kafka_<scala-version>-<version>.tgz` |
| `kafka_mirror_url` | leer, Pflicht | URL zum Archiv auf dem Nexus/Artifactory-Mirror |
| `kafka_install_dir` | `/opt/kafka` | Ziel für das entpackte Archiv (`--strip-components=1`) |
| `kafka_data_dir` | `<kafka_install_dir>/data` | Datenverzeichnis, das das Playbook anlegt |
| `kafka_health_check_timeout` | `60` | Sekunden, die der Health-Check auf den Listener-Port wartet |

`env_name` kommt aus `inventory/<env>/group_vars/all.yml` und erscheint im Kopf von `server.properties`,
in der Unit-Beschreibung und im Kommentar der JAAS-Datei.
