# Energieverbrauch und CO2eq-Emissionen von Java-Anwendungen mit OpenTelemetry schätzen

## Warum der Energieverbrauch von Software wichtig ist

Je nachdem, wie weit man die Lieferkette mitzählt, verursacht der IKT-Sektor zwischen 2 und 4 Prozent der weltweiten Treibhausgasemissionen [1]. Das ist ungefähr so viel wie der Luftverkehr [2]. Die EU-Richtlinie zur Nachhaltigkeitsberichterstattung (Corporate Sustainability Reporting Directive, CSRD) [3] verpflichtet große Unternehmen, über ihre Klimawirkung zu berichten. Auch Kunden fragen nach dem CO2-Fußabdruck der Dienste, die sie einkaufen. Die Spezifikation Software Carbon Intensity (SCI) der Green Software Foundation ist inzwischen als ISO/IEC 21031:2024 genormt [4]. Sie legt fest, wie man die Emissionen von Software pro funktionaler Einheit berechnet, also pro Arbeitsschritt, den die Software erledigt. Um echte Werte für eine solche Einheit zu bekommen, messen Sie die Größen, die Sie selbst beeinflussen (z. B. den Ressourcenverbrauch). Die übrigen Größen (z. B. die Emissionen des Stromnetzes) leiten Sie aus vorhandenen Daten ab.

Spezialisierte Werkzeuge wie JoularJX [5], Scaphandre und Kepler lesen die RAPL-Schnittstelle von Intel aus. RAPL meldet den Energieverbrauch pro CPU-Sockel. Die Werte stammen aus Zählern auf dem Chip, die in kurzen Abständen abgefragt werden [6]. Bei mehreren Prozessorgenerationen beruht RAPL selbst auf einem Modell. Trotzdem kommt es einer Hardware-Referenz am nächsten, die ein Server bietet. RAPL braucht aber direkten Zugriff auf die Hardware, und den gewähren AWS, Google Cloud (GCP) und Azure auf virtuellen Instanzen selten. Modellbasierte Werkzeuge schätzen die Energie deshalb aus Metriken, die es in der Cloud *gibt*: CPU-Zeit, Heap-Allokation sowie Festplatten- und Netzwerk-I/O. Mit veröffentlichten Leistungsdaten der Hardware rechnen sie diese Werte in Leistungsaufnahme um. Solche Ansätze brauchen weder Root-Rechte noch Änderungen am Code der Anwendung. OTJAE geht diesen Weg und schätzt die Leistung aus der Ressourcennutzung.

## Was ist OTJAE?

Die OpenTelemetry Java Agent Extension (OTJAE) [7] ist eine Open-Source-Erweiterung für den offiziellen OpenTelemetry-Agenten, der Java-Anwendungen automatisch instrumentiert [8]. Wenn Sie OpenTelemetry schon nutzen, brauchen Sie für OTJAE nur ein JVM-Flag oder eine Abhängigkeit. OTJAE erfasst für jede Transaktion im Trace vier Signale zum Ressourcenbedarf. Zwei davon sind standardmäßig aktiv, zwei müssen Sie einschalten:

| Dimension | Einheit | Plattform |
|-----------|---------|-----------|
| CPU-Zeit | Millisekunden | Linux, macOS, Windows |
| Heap-Allokation | Bytes | Linux, macOS, Windows |
| Festplatten-I/O (Lesen + Schreiben) | Bytes | Linux (Kernel >= 3.17; Opt-in) |
| Netzwerk-I/O (Lesen + Schreiben) | Bytes | Linux (Kernel >= 3.17; Opt-in) |

*Tabelle 1: Ressourcenbedarf, den OTJAE pro Transaktion erfasst*

Diese Signale fließen in ein Energiemodell. Es rechnet den Ressourcenbedarf in Leistung der Hardware um, die Leistung in Energie und die Energie in CO2eq. Das Modell arbeitet auf zwei Ebenen: für den ganzen Prozess und für jede einzelne Transaktion. So sehen Sie, welche Endpunkte am meisten Emissionen verursachen. Die mitgelieferten Dashboards zeigen die Sicht pro Transaktion. Das Modell folgt der Methodik von Cloud Carbon Footprint (CCF) [9]. Es deckt Instanzen bei AWS, Azure und GCP ab, aber auch eigene Hardware im Rechenzentrum (On-Premises).

## Wie die Zahlen berechnet werden

![Erfassung des Ressourcenbedarfs pro Transaktion über mehrere Anwendungen hinweg (Quelle: OTJAE-Repository [7])](../img/extension_data_capture.png){fig-alt="Diagramm: Die Transaktionen 1 bis N laufen durch mehrere Anwendungen, die mit OpenTelemetry und der Erweiterung instrumentiert sind. Für jede Transaktion wird in jeder Anwendung der Bedarf an CPU, Arbeitsspeicher, Storage und Netzwerk erfasst"}

Die CCF-Methodik rechnet den erfassten Ressourcenbedarf in Leistung um. Beschrieben und evaluiert ist das in [10, 11]. Für die CPU nimmt das Modell die CPU-Auslastung des Java-Prozesses. Damit interpoliert es linear zwischen der Leerlauf- und der Maximalleistung des Prozessors pro vCPU. Diese Leistung verteilt es dann auf die einzelnen Transaktionen, je nach ihrem Anteil am CPU-Bedarf des Prozesses. Die gesamte Leerlaufleistung der Instanz wird also der JVM zugerechnet. Das passt zu einem Container oder einer VM, auf der nur ein Dienst läuft. Für Arbeitsspeicher, Storage und Netzwerk multipliziert das Modell den Bedarf jeder Transaktion mit dem passenden Energiekoeffizienten aus CCF. Der SCI-Wert in den mitgelieferten Dashboards umfasst derzeit nur CPU, Arbeitsspeicher und die anteiligen grauen Emissionen.

Leistung mal Zeit ergibt Energie. Das Modell rechnet diese Energie mit dem Emissionsfaktor des regionalen Stromnetzes in Emissionen um. Dazu kommt ein Anteil an den grauen Emissionen der Hardware, also an dem CO2, das bei ihrer Herstellung entstanden ist.

Für Cloud-Deployments sind all diese Werte aus dem CCF-Datensatz vorbelegt: Leerlauf- und Maximalleistung des Prozessors, Leistung des Arbeitsspeichers, PUE (Power Usage Effectiveness, das Verhältnis der Gesamtleistung des Rechenzentrums zur Leistung der IT-Geräte), graue Emissionen und die Emissionsfaktoren der regionalen Stromnetze.

## Die eigene Anwendung instrumentieren

### Die passende Variante wählen

OTJAE lässt sich auf zwei Arten einbinden:

| | Java-Agent (Variante A) | CDI-Bibliothek (Variante B) |
|---|---|---|
| Spring Boot | Ja, und die einzige Möglichkeit | Nicht anwendbar |
| Quarkus | Ja (JVM-Modus) | Bevorzugt (Anmeldung bei GitHub Packages nötig) |
| Jakarta EE | Ja | Bevorzugt (Anmeldung bei GitHub Packages nötig) |
| Reine JVM | Ja, und die einzige Möglichkeit | Nicht anwendbar |

*Tabelle 2: Varianten der Einbindung je Framework*

Variante A lädt OTJAE über ein JVM-Flag. Sie funktioniert überall, wo Sie die Startparameter selbst festlegen. Variante B nutzt die automatische Erkennung von CDI-Beans. Für Quarkus und Jakarta EE ist sie sauberer, verlangt aber eine einmalige Anmeldung bei GitHub Packages.

Für beide Varianten brauchen Sie ein Backend. OTJAE sendet normale OpenTelemetry-Signale, daher funktioniert jedes kompatible Backend. Falls Sie keines haben: Das Repository [7] enthält einen Docker-Compose-Stack mit Prometheus, Grafana und einem OpenTelemetry Collector. Den Startbefehl finden Sie im Abschnitt *So sieht es in der Praxis aus*.

### Variante A: JVM-Flags (Spring Boot, reine JVM)

#### Schritt 1: Die JARs herunterladen

```bash
# OpenTelemetry Java Agent
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar

# OpenTelemetry Java Agent Extension (OTJAE)
curl -L -o io.retit.opentelemetry.javaagent.extension.jar \
  https://github.com/RETIT/opentelemetry-javaagent-extension/releases/latest/download/io.retit.opentelemetry.javaagent.extension.jar
```

#### Schritt 2: Die Anwendung mit dem Agenten starten

```bash
java \
  -javaagent:./opentelemetry-javaagent.jar \
  -Dotel.javaagent.extensions=./io.retit.opentelemetry.javaagent.extension.jar \
  -Dotel.service.name=your-service \
  -jar ./your-application.jar
```

OTJAE erfasst jetzt bei jedem Span den Bedarf an CPU und Heap. Festplatte und Netzwerk folgen in Schritt 3. Der OpenTelemetry-Agent exportiert standardmäßig per OTLP über HTTP an `http://localhost:4318`. Dort nimmt der Docker-Compose-Stack aus dem Repository die Daten an. Für ein anderes Backend ergänzen Sie `-Dotel.exporter.otlp.endpoint=http://<your-collector>:4318`.

#### Schritt 3: Cloud- oder Hardwareprofil für die Emissionsschätzung ergänzen

Ohne Cloud-Profil erfasst die Erweiterung zwar den Ressourcenbedarf, kann ihn aber nicht in Energie oder CO2eq umrechnen. Ergänzen Sie den Befehl aus Schritt 2 vor `-jar` um diese drei Systemeigenschaften:

```bash
  -Dio.retit.emissions.cloud.provider=aws \
  -Dio.retit.emissions.cloud.provider.region=eu-central-1 \
  -Dio.retit.emissions.cloud.provider.instance.type=t3.medium \
```

Unter Linux schalten zwei weitere Eigenschaften die optionalen Signale ein:

```bash
  -Dio.retit.log.disk.demand=true \
  -Dio.retit.log.network.demand=true \
```

Für GCP oder Azure ersetzen Sie `aws` durch `gcp` oder `azure` und passen Region und Instanztyp an. Für eigene Hardware setzen Sie `io.retit.emissions.cloud.provider=OnPremise`. Dazu geben Sie folgende Werte an: die Leerlauf- und Spitzenleistung pro vCPU (aus SPECpower_ssj2008 [12]), einen PUE-Wert für Ihr Rechenzentrum, den Emissionsfaktor des Stromnetzes in Ihrem Land und die grauen Emissionen der Hardware. Für Deutschland lag der Faktor 2025 bei rund 344 g CO2/kWh (nur direktes CO2) [13], nach 379 g im Jahr 2023. Der On-Premises-Standardwert der Erweiterung ist 342 g CO2eq/kWh. Das ist ein Wert von ElectricityMaps für Deutschland im Jahr 2025.

Für On-Premises sind die grauen Emissionen standardmäßig null. Solange Sie keinen Wert setzen, fehlt das CO2 aus der Herstellung in Ihren Zahlen. Werte dafür bekommen Sie von Ihrem Hersteller oder von Boavizta [14].

### Variante B: Java-Abhängigkeit (Quarkus und andere CDI-Frameworks)

Auf einem Framework mit CDI wie Quarkus brauchen Sie mit dem aktuellen Release [7] keine JVM-Flags. Sie fügen eine Abhängigkeit hinzu, und die automatische Bean-Erkennung von CDI bindet den Span-Prozessor ein.

Die CDI-Bibliothek wird derzeit über GitHub Packages verteilt, nicht über Maven Central. `mvn compile` funktioniert deshalb nicht ohne Weiteres. Sie brauchen ein GitHub Personal Access Token (PAT) und einen einmaligen Eintrag in `~/.m2/settings.xml`. Gradle-Projekte brauchen das entsprechende GitHub-Packages-Repository samt Zugangsdaten.

#### Schritt 1: Bei GitHub Packages anmelden

GitHub Packages verlangt ein PAT mit dem Scope `read:packages`, auch für öffentliche Repositories. Tragen Sie Ihre Zugangsdaten in `~/.m2/settings.xml` ein:

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>YOUR_PAT_WITH_READ_PACKAGES</password>
    </server>
  </servers>
</settings>
```

Danach tragen Sie das Repository in Ihre `pom.xml` ein:

```xml
<repositories>
  <repository>
    <id>github</id>
    <name>GitHub RETIT Apache Maven Packages</name>
    <url>
      https://maven.pkg.github.com/RETIT/opentelemetry-javaagent-extension
    </url>
  </repository>
</repositories>
```

#### Schritt 2: Die Abhängigkeit hinzufügen

```xml
<dependency>
  <groupId>io.retit</groupId>
  <artifactId>opentelemetry-java-agent-extension-cdi-library</artifactId>
  <version>v0.1.3-beta</version>
</dependency>
```

Für Quarkus muss außerdem `quarkus-opentelemetry` im Classpath liegen. Es stellt das SDK bereit, in das sich die Bibliothek einklinkt. In Quarkus-Diensten, die Traces exportieren, ist es meist schon vorhanden.

#### Schritt 3: Über application.properties konfigurieren

Im CDI-Modus gelten dieselben OTJAE-Eigenschaften. Sie setzen sie in der `application.properties` von Quarkus:

```properties
# OTLP-Exporter (gRPC, Quarkus-Standard): zeigt auf Ihren OpenTelemetry Collector
quarkus.otel.exporter.otlp.endpoint=http://localhost:4317

# OTJAE-Cloud-Profil
io.retit.emissions.cloud.provider=aws
io.retit.emissions.cloud.provider.region=eu-central-1
io.retit.emissions.cloud.provider.instance.type=t3.medium
```

Umgebungsvariablen funktionieren auch. Ersetzen Sie dazu Punkte durch Unterstriche und schreiben Sie alles groß. Ein vollständiges Beispiel liegt im Beispielverzeichnis [15].

## So sieht es in der Praxis aus

Das Repository [7] enthält ein Spring-Boot-Beispiel. Es ist dieselbe Anwendung, die auch die Validierungsstudie [10] verwendet hat. Unter `http://localhost:8081/test-rest-endpoint/` stellt sie die Endpunkte `GET /getData`, `POST /postData` und `DELETE /deleteData` bereit. Die drei Endpunkte unterscheiden sich darin, wie viel Arbeit sie leisten. Zum Bauen brauchen Sie JDK 21 oder neuer, für den Backend-Stack einen laufenden Docker-Daemon. Der Maven-Build legt beide Agent-JARs in `target/jib/otel/` ab. Für Ihre eigene Anwendung nehmen Sie die JAR-Pfade aus Variante A, Schritt 1.

```bash
# Projekt bauen (jib.skip überspringt den Container-Build, der einen laufenden Docker-Daemon braucht)
./mvnw clean package -pl extension,examples/spring-rest-service -am -Djib.skip=true -DskipTests

# Backend starten (Prometheus + Grafana + OpenTelemetry Collector)
docker compose -f examples/docker/docker-compose.yml up -d
docker ps   # grafana, otel-col und prometheus sollten laufen

# Instrumentierte App starten (AWS eu-central-1, t3.medium). Sie belegt dieses Terminal.
cd examples/spring-rest-service
java -javaagent:./target/jib/otel/opentelemetry-javaagent.jar \
  -Dotel.javaagent.extensions=./target/jib/otel/io.retit.opentelemetry.javaagent.extension.jar \
  -Dotel.service.name=spring-app \
  -Dotel.logs.exporter=none \
  -Dio.retit.emissions.cloud.provider=aws \
  -Dio.retit.emissions.cloud.provider.region=eu-central-1 \
  -Dio.retit.emissions.cloud.provider.instance.type=t3.medium \
  -jar ./target/spring-rest-service.jar
```

Unter der Last weiter unten brauchte der ganze Stack auf meinem Rechner etwa 250 MB RAM:

```text
$ docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
NAME         CPU %     MEM USAGE / LIMIT
prometheus   0.01%     132.8MiB / 300MiB
grafana      0.06%     51.28MiB / 100MiB
otel-col     49.80%    68.42MiB / 125MiB
```

Solange die App nichts zu tun hat, bleiben die Dashboards leer. Die folgende Schleife schickt 15 Minuten lang Anfragen an alle drei Endpunkte. Mit dieser Last ist auch der Screenshot des Dashboards unten entstanden. Ihre absoluten Werte hängen von Ihrem Rechner ab. Die Reihenfolge der drei Endpunkte sollte aber gleich bleiben.

```bash
# In einem zweiten Terminal
BASE=http://localhost:8081/test-rest-endpoint
end=$((SECONDS+900))   # 15 Minuten lang laufen lassen
while [ $SECONDS -lt $end ]; do
  curl -s "$BASE/getData" -o /dev/null
  curl -s -X POST "$BASE/postData" -o /dev/null
  curl -s -X DELETE "$BASE/deleteData" -o /dev/null
done
```

Öffnen Sie `http://localhost:3000/grafana/dashboards`. Grafana läuft unter dem Unterpfad `/grafana`. Die reine Adresse `http://localhost:3000` leitet deshalb auf eine URL ohne Port weiter, und die lädt nicht.

![Das mitgelieferte Spring-Dashboard (OTJAE v0.1.3-beta, Cloud-Profil AWS t3.medium in eu-central-1, zehn Minuten aus der 15-minütigen Lastschleife oben): SCI in gCO2eq pro Minute für jeden Transaktionstyp, CPU-Bedarf pro Transaktion und für den ganzen Prozess sowie die zugrunde liegenden Emissionsfaktoren.](spring_dashboard_v0.1.3_light.png){fig-alt="Grafana-Dashboard mit SCI-Panels für GET, POST und DELETE, dem CPU-Bedarf pro Transaktion und für den ganzen Prozess sowie den Faktoren der Emissionsberechnung"}

Jeder Endpunkt hat jetzt ein eigenes SCI-Panel. Es zeigt, wie viel g CO2eq alle Anfragen an diesen Endpunkt pro Minute verursachen. Teilen Sie den Wert durch die Zahl der Anfragen pro Minute, dann erhalten Sie den SCI-Wert pro Anfrage. Im Beispielverzeichnis [15] liegen außerdem ein Quarkus-REST-Dienst mit eigenem Dashboard und Beispiele mit reinem JDK für JDK 21 und JDK 8.

## Die Metriken lesen

OTJAE veröffentlicht den Ressourcenbedarf jeder Transaktion als vier Counter: `io.retit.resource.demand.cpu.ms`, `.memory.bytes`, `.storage.bytes` und `.network.bytes`. Sie tragen die Attribute des Spans, etwa die HTTP-Route. So können Sie den Bedarf pro Endpunkt abfragen. Die CPU-Zeit des ganzen Prozesses erscheint getrennt als `io.retit.emissions.java.process.cpu.time`. In Prometheus heißt der erste Counter `io_retit_resource_demand_cpu_ms_milliseconds_total`. In PromQL macht `rate()` aus den aufsummierten Countern einen Wert pro Sekunde. Die vollständigen Metriknamen stehen in der README [7].

OTJAE ist für die synchrone Verarbeitung von Anfragen gebaut. Die Werte zum Ressourcenbedarf stimmen nur, wenn derselbe Thread einen Span startet und beendet. Bei reaktiven Frameworks und virtuellen Threads kann Arbeit zwischen Threads wandern. Dort veröffentlicht OTJAE keine Metriken, die es nicht sicher zuordnen kann.

Die Metriken zur Emissionskonfiguration erscheinen als OpenTelemetry-Gauges. Sie enthalten die Konstanten des Modells, etwa die Leerlauf- und Spitzenleistung der CPU, die Zahl der vCPUs der Instanz, den Emissionsfaktor des Stromnetzes, den PUE und die grauen Emissionen. Die mitgelieferten Dashboards nutzen sie in den SCI-Abfragen, um in Grafana CO2eq zu berechnen. Die meisten davon zeigt auch das Panel Emission Calculation Factors.

## Wie genau ist das in der Praxis?

Eine begutachtete Studie vom Workshop DevOpsSustain 2025 [10] hat die Schätzung von OTJAE auf Prozessebene mit RAPL-Messungen verglichen. Gemessen wurde auf einem Bare-Metal-Server mit zwei Intel-Xeon-Sockeln (OTJAE v0.0.15-alpha). Die Dashboards in v0.1.3-beta nutzen dasselbe Modell. Rechnet man sie mit den Messdaten der Studie nach, weichen sie höchstens 1,5 Prozent von den veröffentlichten Leistungswerten pro Transaktion ab. Je höher die Last, desto näher kam die Schätzung an RAPL heran. Bei 25 Prozent CPU-Auslastung erreichte die Schätzung von OTJAE 59 Prozent der von RAPL gemessenen Leistung, bei 98 Prozent Auslastung 98 Prozent. Auf jeder Laststufe blieb sie unter dem RAPL-Wert.

Die Abweichung bei niedriger Last ist zu erwarten, denn die Leistung steigt nicht linear mit der Auslastung. Die Studie hat auf Prozessebene und auf Bare Metal gemessen. Leerlauf- und Maximalleistung im Modell stammten aus RAPL-Messungen desselben Servers. Ob die CCF-Durchschnittswerte in der Cloud ähnlich genau sind, ist nicht validiert. Betrachten Sie die Zahlen von OTJAE als Untergrenze, besonders wenn die CPU dauerhaft unter etwa 50 Prozent ausgelastet ist.

OTJAE liest die Werte zum Ressourcenbedarf zweimal pro Span, am Anfang und am Ende. In der Validierungsstudie [10] hat OTJAE keinen nennenswerten Overhead verursacht. Auf drei Laststufen lag die CPU-Auslastung höchstens etwa 1,5 Prozentpunkte und die Leistungsaufnahme des Systems höchstens etwa 1 W neben der Messung ohne Instrumentierung.

## Was Sie als Nächstes ausprobieren können

1. Einen Lasttest fahren. Das Beispiel enthält einen Testplan für Apache JMeter [16] unter `examples/spring-rest-service/src/test/resources/jmeter_testplan.jmx`. Starten Sie ihn und sehen Sie zu, wie sich die Dashboards in Echtzeit aktualisieren.

2. Die Region wechseln. Ersetzen Sie zum Beispiel `eu-central-1` durch `eu-north-1`. Die Werte in den SCI-Panels sinken, weil der Emissionsfaktor des Stromnetzes von 338 g CO2eq/kWh in Frankfurt auf 8 g in Stockholm fällt. Beide Werte stammen aus dem CCF-Datensatz. Welchen Faktor das Modell nutzt, sehen Sie mit der Abfrage `io_retit_emissions_gef` in Prometheus. Die Metrik gibt ihn in kg CO2eq/kWh an, Frankfurt erscheint also als `0.338`.

3. Ein Energiebudget in die CI einbauen. Fahren Sie in Ihrer Pipeline einen Lasttest und fragen Sie in Prometheus den CPU-Bedarf einer Transaktion pro Anfrage ab. Überschreitet er einen Schwellenwert, lassen Sie den Build fehlschlagen.

## Fazit

Mit OTJAE können Sie die CO2eq-Emissionen von Java-Anwendungen in der Cloud praktisch schätzen, auch dort, wo RAPL meist nicht verfügbar ist. Im Spring-Beispiel zeigten die Dashboards deutliche Unterschiede zwischen den Endpunkten. Bei meinem Lauf brauchte eine DELETE-Anfrage etwa viermal so viel CPU-Zeit wie eine GET-Anfrage (19,4 ms gegenüber 4,8 ms). Der Wechsel der Region von Frankfurt nach Stockholm senkte den Emissionsfaktor des Stromnetzes deutlich, ohne dass sich eine Zeile Code änderte.

Laut Validierungsstudie liegen die Schätzungen unter Last nah an den RAPL-Messungen. Wenn die Maschine meist im Leerlauf ist, sind sie eine Untergrenze. Bisher ist nur das CPU-Modell validiert.

OTJAE ist noch in der Beta-Phase. Zum Zeitpunkt des Schreibens (Oktober 2026) ist v0.1.3-beta das neueste Release. Metriknamen und Konfigurationsoptionen können sich noch ändern. Prüfen Sie deshalb die README [7] für Ihre Version.

*Quellcode, Beispiele und die mitgelieferten Dashboards finden Sie unter github.com/RETIT/opentelemetry-javaagent-extension [7], lizenziert unter Apache 2.0.*

### Über den Autor

Manuel Steinberg ist Doktorand an der Hochschule München. Er forscht dazu, wie man den Energiebedarf von Softwareanwendungen misst.

## Literatur

[1] C. Freitag et al.: The real climate and transformative impact of ICT: A critique of estimates, trends, and regulations. Patterns 2(9), 100340, 2021. <https://pmc.ncbi.nlm.nih.gov/articles/PMC8441580/>

[2] International Energy Agency (IEA): Aviation: Activity, energy demand and emissions. <https://www.iea.org/energy-system/transport/aviation>

[3] Directive (EU) 2022/2464 (Corporate Sustainability Reporting Directive). Official Journal of the EU, L 322, 2022. <https://eur-lex.europa.eu/eli/dir/2022/2464/oj/eng>

[4] Green Software Foundation: Software Carbon Intensity (SCI) Specification. <https://sci.greensoftware.foundation/>; ISO/IEC 21031:2024, Information technology: Software Carbon Intensity (SCI) specification. ISO, 2024. <https://www.iso.org/standard/86612.html>

[5] A. Noureddine: PowerJoular and JoularJX: Multi-Platform Software Power Monitoring Tools. 18th International Conference on Intelligent Environments (IE 2022), 2022. <https://github.com/joular/joularjx>

[6] M. Dauner, M. Steinberg, A. Brunnert, B. Schicker, B. Zönnchen: Evaluating the Influence of Measurement Frequency on Energy Readings Using Intel RAPL and NVIDIA NVML. HotCarbon Workshop on Sustainable Computer Systems, Seattle, WA, USA. ACM SIGENERGY Energy Informatics Review 6(2), 2026. <https://hotcarbon.org/assets/2026/paper-46.pdf>

[7] RETIT GmbH: OpenTelemetry Java Agent Extension (OTJAE). GitHub-Repository. <https://github.com/RETIT/opentelemetry-javaagent-extension>

[8] OpenTelemetry: OpenTelemetry Instrumentation for Java. GitHub-Repository. <https://github.com/open-telemetry/opentelemetry-java-instrumentation>

[9] Cloud Carbon Footprint: Methodology. <https://www.cloudcarbonfootprint.org/docs/methodology/>

[10] A. Brunnert: Evaluating the Accuracy of Software Energy Consumption Models for Java Applications at Process and Transaction Levels. Proceedings of the 33rd ACM International Conference on the Foundations of Software Engineering (FSE Companion '25), Trondheim, Norway, ACM, 2025, pp. 1441–1448. <https://doi.org/10.1145/3696630.3728709>

[11] A. Brunnert, F. Gutzy: Extending the OpenTelemetry Java Auto-Instrumentation Agent to Publish Green Software Metrics. Softwaretechnik-Trends Band 44, Heft 4, Gesellschaft für Informatik e.V., 2024. <https://dl.gi.de/items/3cbc03f9-64b5-41a8-be00-d45cea2412cb>

[12] Standard Performance Evaluation Corporation (SPEC): SPECpower_ssj2008 Results. <https://www.spec.org/power_ssj2008/results/>

[13] Umweltbundesamt: CO2-Emissionen pro Kilowattstunde Strom 2025 nur leicht gesunken. 2026. <https://www.umweltbundesamt.de/themen/co2-emissionen-pro-kilowattstunde-strom-2025-nur>

[14] Boavizta: Datavizta. <https://dataviz.boavizta.org/>

[15] RETIT GmbH: OTJAE-Beispielverzeichnis. GitHub-Repository. <https://github.com/RETIT/opentelemetry-javaagent-extension/tree/main/examples>

[16] Apache Software Foundation: Apache JMeter. <https://jmeter.apache.org/>
