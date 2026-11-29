# Inventory und Stufen

Diese Datei beschreibt die Stufen unter `inventory/` und die Gruppen und Variablen, die jedes Inventory
enthält. Außerdem erklärt sie, wie man eine neue Stufe oder einen weiteren Host ergänzt.

## Aufbau

Jede Stufe hat ein eigenes Verzeichnis mit zwei Dateien:

```text
inventory/<env>/hosts.ini              # Hosts, Gruppen, Host-Variablen
inventory/<env>/group_vars/all.yml     # Variablen für alle Hosts der Stufe
```

Die Playbooks bekommen die Stufe über `-i`:

```bash
ansible-playbook -i inventory/<env>/hosts.ini install-zookeeper.yml
ansible-playbook -i inventory/<env>/hosts.ini install-kafka.yml
```

Ansible lädt `group_vars/all.yml` automatisch, weil die Datei neben `hosts.ini` liegt. Die Gruppe `all`
umfasst Kafka- und ZooKeeper-Hosts, deshalb sehen beide Playbooks dieselben Werte.

## Stufen

| Stufe | Kafka-Broker | ZooKeeper-Knoten | Partitionen | Replikationsfaktor | `min.insync.replicas` | Retention |
| --- | --- | --- | --- | --- | --- | --- |
| `prod` | 3 | 3 | 6 | 3 | 2 | 168 h |
| `atu` | 3 | 3 | 6 | 3 | 2 | 168 h |
| `test` | 1 | 1 | 3 | 1 | 1 | 72 h |
| `entw` | 1 | 1 | 3 | 1 | 1 | 24 h |

Die Hostnamen folgen dem Muster `kafka0N.<env>.example.local` und `zk0N.<env>.example.local`. Außer
`env_name` und den vier Tuning-Werten sind die `all.yml` aller Stufen inhaltlich gleich. Nur
`inventory/prod/group_vars/all.yml` enthält erklärende Kommentare zu den einzelnen Blöcken. In `test` und
`entw` steht der Kommentar, dass die Replikation wegen des einzelnen Brokers auf 1 reduziert ist.

## `hosts.ini`

Jedes Inventory hat zwei Gruppen:

| Gruppe | Playbook | Host-Variable (Pflicht) |
| --- | --- | --- |
| `[kafka]` | `install-kafka.yml` | `kafka_broker_id` |
| `[zookeeper]` | `install-zookeeper.yml` | `zookeeper_id` |

Beispiel aus `inventory/prod/hosts.ini`:

```ini
[kafka]
kafka01.prod.example.local kafka_broker_id=1
kafka02.prod.example.local kafka_broker_id=2
kafka03.prod.example.local kafka_broker_id=3

[kafka:vars]
ansible_user=ansible

[zookeeper]
zk01.prod.example.local zookeeper_id=1
zk02.prod.example.local zookeeper_id=2
zk03.prod.example.local zookeeper_id=3

[zookeeper:vars]
ansible_user=ansible
```

Die IDs stehen als Host-Variable in `hosts.ini` und nicht in `group_vars`, weil sie je Host eindeutig sein
müssen. Fehlt eine ID, bricht das jeweilige Playbook mit einem `assert` ab.

`ansible_user` setzen die Abschnitte `[kafka:vars]` und `[zookeeper:vars]` auf `ansible`. Dieser User ist
auch der Default für `kafka_service_user` und `zookeeper_service_user`, also der User, unter dem die systemd
User-Units laufen.

Die Templates und das Playbook verwenden `ansible_host`, wenn die Variable gesetzt ist, sonst den
Inventory-Namen. Das betrifft `advertised.listeners`, `zookeeper.connect`, die `server.X`-Zeilen in
`zoo.cfg` und den Health-Check. Eine abweichende Adresse lässt sich daher mit `ansible_host=<adresse>` in
der Host-Zeile setzen.

Die Gruppe `[zookeeper]` muss auch beim Kafka-Lauf gefüllt sein. `install-kafka.yml` prüft das und berechnet
daraus `zookeeper.connect`.

## `group_vars/all.yml`

Die Variablen sind in Blöcke gegliedert:

| Block | Variablen |
| --- | --- |
| Stufe | `env_name` |
| Download | `kafka_version`, `kafka_scala_version`, `kafka_mirror_url`, `zookeeper_version`, `zookeeper_mirror_url` |
| Pfade und Java | `kafka_install_dir`, `kafka_java_home`, `zookeeper_install_dir`, `zookeeper_java_home` |
| TLS Kafka | `kafka_ssl_keystore_location`, `kafka_ssl_keystore_password`, `kafka_ssl_key_password`, `kafka_ssl_truststore_location`, `kafka_ssl_truststore_password`, `kafka_ssl_client_auth` |
| TLS ZooKeeper | `zookeeper_tls_enabled`, `zookeeper_ssl_keystore_location`, `zookeeper_ssl_keystore_password`, `zookeeper_ssl_truststore_location`, `zookeeper_ssl_truststore_password`, `zookeeper_ssl_client_auth` |
| SASL | `kafka_sasl_mechanism`, `kafka_inter_broker_username`, `kafka_inter_broker_password`, `kafka_jaas_users`, `kafka_super_users`, `zookeeper_sasl_enabled`, `zookeeper_kafka_sasl_username`, `zookeeper_kafka_sasl_password` |
| Tuning | `kafka_num_partitions`, `kafka_default_replication_factor`, `kafka_min_insync_replicas`, `kafka_log_retention_hours` |

`env_name` hat keinen Default. Die Templates schreiben den Wert in die Kommentare von `server.properties`
und `zoo.cfg`, in die Beschreibung der systemd-Units und in die JAAS-Datei von Kafka.

`kafka_mirror_url` und `zookeeper_mirror_url` sind Pflicht. Ohne sie bricht das Playbook ab. Alle
Passwort-Variablen stehen auf `"CHANGE-ME"` und müssen vor dem ersten Lauf durch Vault-verschlüsselte Werte
ersetzt werden, siehe [vault.md](../vault.md).

Welche Einstellung in `server.properties` und `zoo.cfg` aus welcher Variable entsteht und welche weiteren
Variablen mit Default es gibt, beschreiben [templates/kafka/kafka.md](../templates/kafka/kafka.md) und
[templates/zookeeper/zookeeper.md](../templates/zookeeper/zookeeper.md).

## Neue Stufe anlegen

1. Ein bestehendes Verzeichnis mit passender Größe kopieren, für drei Broker z. B. `prod` oder `atu`, für
   einen Broker `test` oder `entw`:

   ```bash
   cp -r inventory/atu inventory/<neu>
   ```

2. In `inventory/<neu>/group_vars/all.yml` den Wert `env_name: <neu>` setzen.
3. In `inventory/<neu>/hosts.ini` die Hostnamen eintragen und jedem Host eine eindeutige
   `kafka_broker_id` bzw. `zookeeper_id` geben.
4. Mirror-URLs, Pfade, Java-Pfad und Keystore-Pfade in `all.yml` prüfen.
5. Die Tuning-Werte an die Zahl der Broker anpassen. `test` und `entw` zeigen das für einen einzelnen
   Broker mit Replikationsfaktor 1 und `min.insync.replicas` 1.
6. Die Passwörter mit `ansible-vault` setzen. Jede Stufe hat eigene Werte und braucht eine eigene
   Vault-Verschlüsselung, siehe [vault.md](../vault.md).
7. Zuerst ZooKeeper und danach Kafka installieren:

   ```bash
   ansible-playbook -i inventory/<neu>/hosts.ini install-zookeeper.yml --ask-vault-pass
   ansible-playbook -i inventory/<neu>/hosts.ini install-kafka.yml --ask-vault-pass
   ```

## Host ergänzen

### Kafka-Broker

1. Eine Zeile in `[kafka]` ergänzen, z. B. `kafka04.prod.example.local kafka_broker_id=4`. Die ID darf in
   der Stufe noch nicht vergeben sein.
2. `install-kafka.yml` für die Stufe laufen lassen. Das Playbook arbeitet mit `serial: 1` einen Host nach
   dem anderen ab. Auf den vorhandenen Brokern ändert sich nichts, solange ihre gerenderten Dateien gleich
   bleiben, und der Handler startet sie dann nicht neu.

### ZooKeeper-Knoten

1. Eine Zeile in `[zookeeper]` ergänzen, z. B. `zk04.prod.example.local zookeeper_id=4`, mit einer noch
   freien ID.
2. `install-zookeeper.yml` für die Stufe laufen lassen. Die Ensemble-Liste in `zoo.cfg` enthält alle Hosts
   der Gruppe. Sie ändert sich deshalb auf jedem ZooKeeper-Knoten, und der Handler startet jeden Knoten der
   Reihe nach neu.
3. `install-kafka.yml` laufen lassen. `zookeeper.connect` enthält ebenfalls alle ZooKeeper-Hosts, deshalb
   ändert sich `server.properties` auf jedem Broker, und jeder Broker startet neu.
