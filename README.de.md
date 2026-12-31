<img src="assets/icon-512.png" alt="StudioMeyer CRM" width="72" />

# StudioMeyer CRM

[English](README.md) · [KI verbinden](https://studiomeyer.io/de/services/crm) · [Whitepaper](https://studiomeyer.io/de/services/crm/whitepaper) · [Beispiele](examples/README.md)

Verwalte Kontakte, Firmen, Angebote und Wiedervorlagen direkt in deinem KI-Assistenten. StudioMeyer CRM stellt 37 Werkzeuge, vier Resources und drei Prompts über MCP bereit. Clients mit MCP Apps können die Vertriebspipeline direkt im Chat anzeigen.

## Deine KI verbinden

```text
https://crm.studiomeyer.io/mcp
```

Melde dich über OAuth 2.1 mit Google, GitHub, Discord oder per E-Mail an. Bei der Anmeldung per E-Mail kannst du den Link öffnen oder den achtstelligen Code aus derselben Nachricht eingeben. Prüfe die angeforderten Berechtigungen, bevor du den Zugriff bestätigst.

### Claude Desktop / Cowork

Öffne in den Einstellungen die Connectors und füge einen eigenen Connector mit der Serveradresse hinzu.

### Claude Code

```bash
claude mcp add --transport http crm https://crm.studiomeyer.io/mcp
```

### Cursor

Füge in den MCP-Einstellungen einen HTTP-Server mit der Serveradresse hinzu und melde dich im Browser an. Unter [Beispiele](examples/README.md) findest du auch Konfigurationen für Cursor und VS Code.

### Grok Bot

Sende diesen Prompt und öffne die Anmeldekarte im Chat.

> Verbinde StudioMeyer CRM für mich unter https://crm.studiomeyer.io/mcp. Lies nach der Anmeldung den crm_guide.

### ChatGPT

Dein Workspace muss eigene MCP-Server erlauben. Öffne im Web die Plugins, füge einen eigenen MCP-Server hinzu und verwende die Serveradresse. Wähle OAuth, melde dich an und prüfe die verfügbaren Werkzeuge.

### Andere Clients mit lokaler Bridge

```bash
npx mcp-remote https://crm.studiomeyer.io/mcp
```

## Im Alltag nutzen

- Firmen, Kontakte, Leads und Angebote verwalten, Interaktionen und Notizen erfassen.
- Offene Angebote nach Vertriebsphase anzeigen, Umsätze auswerten und überfällige Wiedervorlagen finden.
- Kontakte und Firmen mithilfe der Volltext- und unscharfen Suche finden, auch bei deutschen Umlauten.
- CSV- oder JSON-Importe mit Vorschau prüfen und Daten exportieren.
- Auskunft und Löschung über `crm_gdpr` vorbereiten. Zeige dir bei Löschungen zunächst mit `dryRun: true` die betroffenen Daten an.

Probiere zum Beispiel „Zeige mir die überfälligen Wiedervorlagen und Angebote ohne nächsten Schritt. Lass alle Einträge unverändert.“

## MCP-Werkzeuge

Der gehostete Dienst meldet Version 2.22.3 (30. Dezember 2026, [Live-Status](https://crm.studiomeyer.io/health)). Die vollständige [Werkzeugreferenz](README.md#tools-37) enthält alle 37 Werkzeuge. Vor dem Anlegen oder Ändern von Daten kann dein Assistent mit `crm_schema` die Felder und zulässigen Werte prüfen.

| Anwendungsfall | Beispielwerkzeuge |
| --- | --- |
| Firmen und Kontakte | `crm_company`, `crm_list_companies`, `crm_contact`, `crm_list_contacts` |
| Angebote und Pipeline | `crm_deal`, `crm_list_deals`, `crm_get_pipeline` |
| Leads und Wiedervorlagen | `crm_lead`, `crm_follow_up`, `crm_attention` |
| Gespräche und Notizen | `crm_log_interaction`, `crm_get_timeline`, `crm_add_note` |
| Suche und Auswertung | `crm_search`, `crm_health_scores`, `crm_dashboard`, `crm_revenue_report` |
| Datenaustausch und Rechte | `crm_import`, `crm_export`, `crm_audit_log`, `crm_gdpr` |

Die vier Resources liefern Pipeline (`crm://pipeline`), Dashboard (`crm://dashboard`), Wiedervorlagen (`crm://follow-ups`) und die interaktive Dashboard-Ansicht (`ui://crm/dashboard.html`). Die drei Prompts `client-review`, `daily-briefing` und `pipeline-forecast` unterstützen die regelmäßige Kundenbetreuung und Planung.

## Hosting und Datenschutz

CRM-Daten werden in PostgreSQL bei Hetzner in Nürnberg, Deutschland (EU), gespeichert. Der Datenzugriff ist auf das jeweilige Konto beschränkt. OAuth 2.1 nutzt PKCE. Ein Audit-Log erfasst Änderungen. Seit Version 2.20.0 liefert eine Auskunft mit der E-Mail-Adresse die zugeordneten Daten einer Person aus mehreren Firmen. Nicht automatisch zuordenbare Einträge werden für die manuelle Prüfung gezählt. Siehe das [Whitepaper](https://studiomeyer.io/de/services/crm/whitepaper) und die [Datenschutzerklärung](https://studiomeyer.io/de/privacy).

[Tarife und Leistungsumfang](https://studiomeyer.io/de/services/crm#pricing)

## Screenshots

![CRM Produktübersicht](assets/screenshots/crm-product-overview.png)

![Vergleich mit einem klassischen CRM](assets/screenshots/crm-vs-classic-comparison.png)

![MCP-Verbindung](assets/screenshots/crm-mcp-quick-connect.png)

## Über das Projekt

[StudioMeyer](https://studiomeyer.io) betreibt den gehosteten CRM-Dienst. Für die Dokumentation, Manifeste und Client-Beispiele hier im Repository gilt die [MIT-Lizenz](LICENSE).

[Änderungen](CHANGELOG.md) · [MCP-Registry](server.json) · [Weitere Connectoren](ECOSYSTEM.md) · [Sicherheit melden](SECURITY.md)

---

StudioMeyer · Ein Gehirn für deine KI · [studiomeyer.io](https://studiomeyer.io)
