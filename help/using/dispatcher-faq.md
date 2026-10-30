---
title: Häufige Dispatcher-Probleme
description: Häufige Probleme bei Adobe Experience Manager Dispatcher
exl-id: 4dcc7318-aba5-4b17-8cf4-190ffefbba75
TQID: https://experienceleague.adobe.com/NQdA2gQ1pBYAiVrjO1arci4qp6cGIKpZZHWimEfB9T0
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b68483fc6956bc0e6c2b1939d2203311da62987e
workflow-type: tm+mt
source-wordcount: 1530
ht-degree: 97%

---

# Häufig gestellte Fragen zu Problemen bei AEM Dispatcher

![Konfigurieren des Dispatchers](assets/CQDispatcher_workflow_v2.png)

## Einführung

### Was genau ist der Dispatcher?

Der Dispatcher ist das Caching- bzw. Lastenausgleichs-Tool von Adobe Experience Manager, das für eine schnelle und dynamische Web-Authoring-Umgebung sorgt. Zum Zwischenspeichern fungiert der Dispatcher als Teil eines HTTP-Servers, z. B. Apache. Das Ziel besteht darin, so viele statische Website-Inhalte wie möglich zu speichern (bzw. zwischenzuspeichern). Und möglichst selten auf das Layout der Suchmaschine der Website zuzugreifen. Beim Lastenausgleich verteilt der Dispatcher Benutzeranfragen (Lasten) auf verschiedene AEM-Instanzen (Renderer).

Zum Caching nutzt das Dispatcher-Modul die Fähigkeit des Webservers, statische Inhalte bereitzustellen. Der Dispatcher legt die zwischengespeicherten Dokumente im Basisverzeichnis auf dem Webserver ab.

### Wie führt der Dispatcher das Caching durch?

Das Dispatcher-Modul nutzt die Fähigkeit des Webservers, statische Inhalte bereitzustellen. Der Dispatcher speichert die zwischengespeicherten Dokumente im Basisverzeichnis auf dem Webserver. Der Dispatcher setzt auf zwei Hauptverfahren zum Aktualisieren des zwischengespeicherten Inhalts, wenn Änderungen an der Website vorgenommen werden:

* **Inhaltsaktualisierungen** entfernen die geänderten Seiten und die Dateien, die sich direkt auf sie beziehen.
* **Automatische Invalidierung** macht automatisch jene Teile des Caches ungültig, die nach einer Aktualisierung möglicherweise veraltet sind. Dies bedeutet beispielsweise, dass entsprechende Seiten als veraltet markiert werden, ohne dass diese gelöscht werden.

### Welche Vorteile hat der Lastenausgleich?

Beim Lastenausgleich werden Benutzeranfragen (Lasten) auf mehrere AEM-Instanzen verteilt. In der folgenden Liste werden die Vorteile des Lastenausgleichs beschrieben:

* **Verbesserte Verarbeitungsleistung**: In der Praxis bedeutet diese Methode, dass der Dispatcher Dokumentanfragen zwischen mehreren AEM-Instanzen aufteilt. Da jede Instanz weniger Dokumente zu verarbeiten hat, sind die Reaktionszeiten kürzer. Der Dispatcher führt interne Statistiken für jede Dokumentenkategorie, sodass die Anforderungen geschätzt und die Abfragen effizient aufgeteilt werden können.
* **Verbesserte Fail-Safe-Abdeckung**: Wenn der Dispatcher von einer Instanz keine Antwort empfängt, werden Anfragen automatisch an eine der anderen Instanzen weitergeleitet. Wenn eine Instanz nicht verfügbar ist, ist die einzige Auswirkung daher eine Verlangsamung der Site, proportional zur verloren gegangenen Rechenleistung.

>[!NOTE]
>
>Weitere Informationen finden Sie auf der Seite [Dispatcher-Übersicht](dispatcher.md).

## Installieren und Konfigurieren

### Wo kann ich das Dispatcher-Modul herunterladen?

Sie können das neueste Dispatcher-Modul über die Seite [Versionshinweise zu Dispatcher](release-notes.md) herunterladen.

### Wie installiere ich das Dispatcher-Modul?

Dies erfahren Sie unter [Installieren des Dispatchers](dispatcher-install.md).

### Wie konfiguriere ich das Dispatcher-Modul?

Dies erfahren Sie unter [Konfigurieren des Dispatchers](dispatcher-configuration.md).

### Wie konfiguriere ich den Dispatcher für die Autoreninstanz?

Ausführliche Anweisungen finden Sie unter [Verwenden des Dispatchers mit einer Autoreninstanz](dispatcher.md#using-a-dispatcher-with-an-author-server).

### Wie konfiguriere ich den Dispatcher mit mehreren Domänen?

Sie können den CQ Dispatcher mit mehreren Domänen konfigurieren, sofern die Domänen die folgenden Bedingungen erfüllen:

* Der Webinhalt für beide Domänen wird in einem einzelnen AEM-Repository gespeichert.
* Die Dateien im Dispatcher-Cache können getrennt für jede Domäne ungültig gemacht werden

Weitere Informationen erhalten Sie unter [Verwenden des Dispatchers mit mehreren Domänen](dispatcher-domains.md).

### Wie konfiguriere ich den Dispatcher so, dass alle Anforderungen eines Benutzers an dieselbe Veröffentlichungsinstanz weitergeleitet werden?

Sie können die Funktion für [Sticky-Verbindungen](dispatcher-configuration.md#identifying-a-sticky-connection-folder-stickyconnectionsfor) verwenden, um sicherzustellen, dass alle Dokumente für einen Benutzer in derselben Instanz von AEM verarbeitet werden. Diese Funktion ist wichtig, wenn Sie personalisierte Seiten und Sitzungsdaten verwenden. Die Daten werden in der Instanz gespeichert. Nachfolgende Anfragen desselben Benutzers müssen daher zu dieser Instanz zurückgegeben werden oder die Daten gehen verloren.

Da durch Sticky-Verbindungen die Fähigkeit des Dispatchers eingeschränkt wird, die Anfragen zu optimieren, sollten Sie diesen Ansatz nur wenn nötig verwenden. Sie können den Ordner mit Sticky-Dokumenten angeben und so sicherstellen, dass alle Dokumente in diesem Ordner für jede Benutzerin bzw. jeden Benutzer in derselben Instanz verarbeitet werden.

### Kann ich Sticky-Verbindungen und Caching gleichzeitig verwenden?

Bei den meisten Seiten, die Sticky-Verbindungen verwenden, sollten Sie die Zwischenspeicherung deaktivieren. Andernfalls wird allen Benutzern unabhängig vom Sitzungsinhalt dieselbe Instanz der Seite angezeigt.

Für einige Anwendungen können sowohl Sticky-Verbindungen als auch Caching verwendet werden. Wenn Sie beispielsweise ein Formular anzeigen, das Daten in eine Sitzung schreibt, können Sie Sticky-Verbindungen und Caching gleichzeitig verwenden.

### Können sich Dispatcher und eine AEM-Veröffentlichungsinstanz auf demselben physischen Computer befinden?

Ja, wenn der Computer ausreichend leistungsfähig ist. Sie sollten jedoch den Dispatcher und die AEM-Veröffentlichungsinstanz auf verschiedenen Computern einrichten.

Normalerweise befindet sich die Veröffentlichungsinstanz in der Firewall und der Dispatcher in der DMZ. Wenn Sie sich dafür entscheiden, dass sich die Veröffentlichungsinstanz und der Dispatcher auf demselben physischen Computer befinden, ist sicherzustellen, dass die Firewall-Einstellungen den direkten Zugriff auf die Veröffentlichungsinstanz über externe Netzwerke verhindern.

### Kann ich nur Dateien mit bestimmten Erweiterungen zwischenspeichern?

Ja. Wenn Sie beispielsweise nur GIF-Dateien zwischenspeichern möchten, geben Sie *.gif im Cache-Abschnitt der Konfigurationsdatei „dispatcher.any“ an.

### Wie lösche ich Dateien aus dem Cache?

Sie können Dateien mittels HTTP-Anfrage aus dem Cache löschen. Nach Empfang der HTTP-Anfrage löscht der Dispatcher die Dateien aus dem Cache. Der Dispatcher speichert die Dateien nur dann erneut im Cache, wenn eine Clientanfrage für die Seite eingeht. Auf diese Weise zwischengespeicherte Dateien zu löschen, empfiehlt sich für Websites mit geringer Wahrscheinlichkeit, gleichzeitige Anfragen für ein und dieselbe Seite zu empfangen.

Die HTTP-Anfrage hat folgende Syntax:

```
POST /dispatcher/invalidate.cache HTTP/1.1
CQ-Action: Activate
CQ-Handle: path-pattern
Content-Length: 0
```

Der Dispatcher leert (löscht) die zwischengespeicherten Dateien und Ordner mit Namen, die dem Wert des Headers des CQ-Handles entsprechen. Beispielsweise entspricht der CQ-Handle mit dem Wert `/content/geomtrixx-outdoors/en`:

Alle Dateien (unabhängig von Dateierweiterungen) mit dem Namen en im Verzeichnis geometrixx-outdoors.
Ein beliebiges Verzeichnis mit dem Namen `_jcr_content` unter dem Verzeichnis en (das, falls vorhanden, zwischengespeicherte Renderings von Unterknoten der Seite enthält).
Das Verzeichnis `en` wird nur gelöscht, wenn die `CQ-Action` `Delete` oder `Deactivate` ist.

Weitere Einzelheiten zu diesem Thema finden Sie unter [Manuelle Invalidierung des Dispatcher-Caches](page-invalidate.md).

### Wie implementiere ich berechtigungssensitive Zwischenspeicherung?

Lesen Sie hierzu [Zwischenspeichern sicherer Inhalte](permissions-cache.md).

### Wie sichere ich die Kommunikation zwischen den Dispatcher- und CQ-Instanzen?

Lesen Sie hierzu die Seiten [Checkliste für die Dispatcher-Sicherheit](security-checklist.md) sowie [Checkliste für die AEM-Sicherheit](https://experienceleague.adobe.com/de/docs/experience-manager-64/administering/security/security-checklist).

### Dispatcher-Problem `jcr:content` geändert in `jcr%3acontent`

**Frage**: Das Unternehmen sah sich vor Kurzem mit einem Problem auf Dispatcher-Ebene konfrontiert. In einem der AJAX-Aufrufe, bei dem einige Daten aus dem CQ-Repository abgerufen wurden, war `jcr:content` enthalten. Das wurde zu `jcr%3acontent` verschlüsselt, was zu einem falschen Ergebnissatz führte.

**Antwort**: Rufen Sie `ResourceResolver.map()` auf, um eine benutzerfreundliche URL für GET-Anfragen zu generieren und Probleme mit dem Dispatcher-Caching zu beheben. Die Methode map() codiert den Doppelpunkt (`:`) in Unterstriche und die Methode resolve() decodiert diese zurück in das SLING JCR-lesbare Format. Verwenden Sie die Methode map(), um die URL zu generieren, die im Ajax-Aufruf verwendet wird.

Weitere Informationen: [https://sling.apache.org/documentation/the-sling-engine/mappings-for-resource-resolution.html#namespace-mangling](https://sling.apache.org/documentation/the-sling-engine/mappings-for-resource-resolution.html#namespace-mangling)

## Dispatcher bereinigen

### Wie konfiguriere ich Dispatcher-Flush-Agenten auf einer Veröffentlichungsinstanz?

Lesen Sie hierzu die Seite [Replikation](https://experienceleague.adobe.com/de/docs/experience-manager-65/content/implementing/deploying/configuring/replication#configuring-your-replication-agents).

### Wie kann ich Probleme bei der Dispatcher-Leerung beheben?

Lesen Sie hierzu diese Artikel zur [Fehlerbehebung](https://experienceleague.adobe.com/search.html?lang=de#q=troubleshooting%20dispatcher%20flushing%20issues&sort=relevancy&f:el_product=[Experience%20Manager]).

Wenn der Dispatcher durch Löschvorgänge geleert wird, können Sie das Problem so umgehen, [wie in diesem Community-Blog-Beitrag von Sensei Martin beschrieben](https://mkalugin-cq.blogspot.com/2012/04/i-have-been-working-on-following.html).

### Wie lösche ich DAM-Assets aus dem Dispatcher-Cache?

Sie können die Funktion zur Kettenreplikation verwenden. Ist diese Funktion aktiviert, sendet der Dispatcher-Flush-Agent eine Leerungsanfrage bei Empfang einer Replikation von der Autoreninstanz.

So aktivieren Sie ihn:

1. Folgen Sie [diesen Schritten](page-invalidate.md#invalidating-dispatcher-cache-from-a-publishing-instance) zur Erstellung von Flushing-Agenten beim Veröffentlichen.
1. Wechseln Sie zur Konfiguration des jeweiligen Agenten.
1. Aktivieren Sie auf der Registerkarte **Auslöser** das Kontrollkästchen **Auf Empfang**.

## Sonstiges

Wie ermittelt Dispatcher, ob ein Dokument aktuell ist?
Um festzustellen, ob ein Dokument aktuell ist, führt der Dispatcher die folgenden Schritte aus:

Dabei wird geprüft, ob das Dokument automatisch ungültig gemacht wird. Ist dies nicht der Fall, wird das Dokument als aktuell betrachtet.
Wenn das Dokument für die automatische Invalidierung konfiguriert ist, prüft Dispatcher, ob es älter oder neuer als die letzte verfügbare Änderung ist. Wenn sie älter ist, fordert der Dispatcher die aktuelle Version von der AEM-Instanz an und ersetzt die Version im Cache.

### Wie werden die Dispatcher-Rückgabedokumente zurückgegeben?

Sie können über die [Dispatcher-Konfigurationsdatei](dispatcher-configuration.md) `dispatcher.any` festlegen, ob der Dispatcher ein Dokument zwischenspeichert. Der Dispatcher überprüft die Anforderung anhand der Liste der Dokumente, die zwischengespeichert werden können. Wenn das Dokument nicht in dieser Liste enthalten ist, fordert der Dispatcher das Dokument von der AEM-Instanz an.

Die `/rules`-Eigenschaft steuert anhand des Dokumentenpfads, welche Dokumente zwischengespeichert werden sollen. Unabhängig von der `/rules`-Eigenschaft werden in folgenden Fällen Dokumente nie zwischengespeichert:

* Der Anfrage-URI enthält ein Fragezeichen `(?)`.
* Dieses gibt eine dynamische Seite an (z. B. ein Suchergebnis), die nicht zwischengespeichert werden muss.
* Die Dateierweiterung fehlt.
* Der Webserver benötigt die Erweiterung, um den Dokumenttyp (den MIME-Typ) zu ermitteln.
* Der Authentifizierungs-Header wurde festgelegt (konfigurierbar).
* Die AEM-Instanz antwortet mit den folgenden Headern:
   * no-cache
   * no-store
   * must-revalidate

Der Dispatcher speichert die zwischengespeicherten Dateien auf dem Webserver, als wären sie Teil einer statischen Website. Wenn ein Benutzer ein zwischengespeichertes Dokument anfordert, überprüft der Dispatcher, ob das Dokument im Dateisystem des Webservers vorhanden ist: Ist dies der Fall, gibt der Dispatcher die Dokumente zurück. Wenn nicht, fordert der Dispatcher das Dokument von der AEM-Instanz an.

>[!NOTE]
>
>Die Methoden GET oder HEAD (für den HTTP-Header) können vom Dispatcher zwischengespeichert werden. Weitere Informationen zum Zwischenspeichern von Antwortheadern finden Sie im Abschnitt [Zwischenspeichern von HTTP-Antwortheadern](dispatcher-configuration.md#caching-http-response-headers).

### Kann ich mehrere Dispatcher in einem Setup implementieren?

Ja. In solchen Fällen müssen beide Dispatcher direkt auf die AEM-Website zugreifen. Ein Dispatcher kann keine Anforderungen aus einem anderen Dispatcher verarbeiten.
