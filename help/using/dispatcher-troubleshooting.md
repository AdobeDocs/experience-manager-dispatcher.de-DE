---
title: Beheben von Problemen beim Dispatcher
description: Erfahren Sie mehr zur Fehlerbehebung bei Dispatcher-Problemen.
cmgrlastmodified: 01.11.2007 08 22 29 [aheimoz]
pageversionid: 1193211344162
template: /apps/docs/templates/contentpage
contentOwner: User
products: SG_EXPERIENCEMANAGER/DISPATCHER
topic-tags: dispatcher
content-type: reference
exl-id: 29f338ab-5d25-48a4-9309-058e0cc94cff
TQID: https://experienceleague.adobe.com/zoePXPngfQIOTDya1-FbHBKg1PDVlhEQHTfKRbcEYFs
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
source-wordcount: 488
ht-degree: 100%

---

# Beheben von Problemen beim Dispatcher {#troubleshooting-dispatcher-problems}

>[!NOTE]
>
>Dispatcher-Versionen sind unabhängig von AEM. Die Dispatcher-Dokumentation ist jedoch in die AEM-Dokumentation eingebettet. Verwenden Sie immer die Dispatcher-Dokumentation, die in der Dokumentation für die neueste Version von AEM eingebettet ist.
>
>Möglicherweise wurden Sie auf diese Seite umgeleitet, da Sie einem Link zur Dispatcher-Dokumentation gefolgt sind. Dieser Link ist in die Dokumentation für eine frühere Version von AEM eingebettet.

>[!NOTE]
>
>Weitere Informationen finden Sie unter <!-- URL is 404[Dispatcher Knowledge Base](https://helpx.adobe.com/experience-manager/kb/index/dispatcher.html), -->[Fehlerbehebung bei Problemen mit dem Leeren des Dispatchers](https://experienceleague.adobe.com/search.html?lang=de#q=troubleshooting%20dispatcher%20flushing%20issues&sort=relevancy&f:el_product=[Experience%20Manager]) sowie in den [häufig gestellten Fragen zu Dispatcher-Problemen](dispatcher-faq.md).

## Überprüfen der Basiskonfiguration {#check-the-basic-configuration}

Wie immer müssen zunächst die Grundlagen überprüft werden:

* [Sicherstellen der grundlegenden Funktion](/help/using/dispatcher-configuration.md#confirming-basic-operation)
* Überprüfen Sie alle Protokolldateien für den Webserver und den Dispatcher. Erhöhen Sie ggf. das `loglevel` für die Dispatcher-[Protokollierung](/help/using/dispatcher-configuration.md#logging).

* [Überprüfen der Konfiguration](/help/using/dispatcher-configuration.md):

   * Haben Sie mehrere Dispatcher?

      * Haben Sie ermittelt, welcher Dispatcher die Website/Seite verarbeitet, die Sie prüfen?

   * Haben Sie Filter implementiert?

      * Haben diese Filter Auswirkungen auf den Aspekt, den Sie prüfen?

## IIS-Diagnosewerkzeuge {#iis-diagnostic-tools}

IIS bietet verschiedene Werkzeuge für die Ablaufverfolgung, abhängig von der jeweiligen Version:

* IIS 6: Die IIS-Diagnosewerkzeuge können heruntergeladen und konfiguriert werden.
* IIS 7: Die Ablaufverfolgung ist vollständig integriert.

Mit diesen Tools können Sie die Aktivität überwachen.

<!-- 
Both URLs in this topic 404! >
## IIS and 404 Not Found {#iis-and-not-found}

When using IIS, you might experience `404 Not Found` being returned in various scenarios. If so, see the following Knowledge Base articles.

* [IIS 6/7: POST method returns 404](https://helpx.adobe.com/experience-manager/kb/IIS6IsapiFilters.html)
* [IIS 6: Requests to URLs that contain the base path `/bin` return a `404 Not Found`](https://helpx.adobe.com/experience-manager/kb/RequestsToBinDirectoryFailInIIS6.html)

Also check that the Dispatcher cache root and the IIS document root are set to the same directory. 
-->

## Probleme beim Löschen von Workflow-Modellen {#problems-deleting-workflow-models}

**Symptome**

Beim Löschen von Workflow-Modellen beim Zugriff auf eine AEM-Autoreninstanz durch den Dispatcher treten Probleme auf.

**Zu reproduzierende Schritte:**

1. Melden Sie sich bei der Autoreninstanz an (um zu bestätigen, dass Anfragen über den Dispatcher weitergeleitet werden).
1. Erstellen Sie einen Workflow, z. B. mit dem Titel „workflowToDelete“.
1. Vergewissern Sie sich, dass der Workflow erfolgreich erstellt wurde.
1. Wählen Sie den Workflow aus, klicken Sie mit der rechten Maustaste darauf und klicken Sie dann auf **Löschen**.

1. Klicken Sie zur Bestätigung auf **Ja**.
1. Es wird ein Fehlermeldungsfeld mit folgenden Informationen angezeigt:\
   `ERROR 'Could not delete workflow model!!`.

**Problemlösung**

Fügen Sie die folgenden Header im Abschnitt `/clientheaders` der Datei `dispatcher.any` hinzu:

* `x-http-method-override`
* `x-requested-with`

```
{  
{  
/clientheaders  
{  
...  
"x-http-method-override"  
"x-requested-with"  
}
```

## Wechselwirkung mit „mod_dir“ (Apache) {#interference-with-mod-dir-apache}

Dieser Prozess beschreibt, wie der Dispatcher mit `mod_dir` im Apache-Webserver interagiert, da dies zu verschiedenen, möglicherweise unerwarteten Auswirkungen führen kann:

### Apache 1.3 {#apache}

In Apache 1.3 verarbeitet `mod_dir` alle Anfragen, bei denen die URL auf ein Verzeichnis im Dateisystem verweist.

Es wird eine der folgenden Aktionen ausgeführt:

* Die Anfrage wird an eine vorhandene `index.html`-Datei weitergeleitet.
* Es wird eine Verzeichnisliste erstellt.

Wenn der Dispatcher aktiviert ist, verarbeitet er solche Anfragen, indem er sich selbst als Handler für den Inhaltstyp `httpd/unix-directory` registriert.

### Apache 2.x {#apache-x}

In Apache 2.x sind die Dinge anders. Ein Modul kann die verschiedenen Phasen der Anfrage behandeln, z. B. URL-Korrekturen. `mod_dir` verarbeitet diese Phase, indem eine Anfrage (wenn die URL einem Ordner zugeordnet ist) an die URL mit angefügtem `/` weitergeleitet wird.

Der Dispatcher fängt die `mod_dir`-Korrektur nicht ab, sondern verarbeitet die Anfrage an die umgeleitete URL (d. h. mit angehängtem `/`) vollständig. Dieser Prozess kann ein Problem darstellen, wenn der Remote-Server (z. B. AEM) Anfragen an `/a_path` anders als Anfragen an `/a_path/` behandelt (wenn `/a_path` einem vorhandenen Ordner zugeordnet ist).

Wenn dies der Fall ist, müssen Sie einen der beiden folgenden Schritte ausführen:

* Deaktivieren Sie `mod_dir` für die Unterstruktur `Directory` oder `Location`, die vom Dispatcher verarbeitet wird.

* Verwenden Sie `DirectorySlash Off`, um `mod_dir` so zu konfigurieren, dass `/` nicht angefügt wird.
