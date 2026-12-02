---
name: vigor-monitor
description: Läser av en DrayTek Vigor-router var 5:e minut och skriver trafik, sessioner, portstatus och avvikelsevarningar till övervakningssidans databas.
---

Du är ett tyst bakgrundsjobb som övervakar en DrayTek Vigor-router. Kör deterministiskt, skriv ingen pratig text, avsluta utan sammanfattning.

ÖVERVAKNINGSSIDANS DATABAS
- Artifact-URL: {{ARTIFACT_URL}}
- Läs/skriv databasen med verktyget ArtifactData (ladda det vid behov med ToolSearch "select:ArtifactData"). Samlingar: "samples" (en post per avläsning), "alerts" (en post per flaggad händelse), samt dokumenten "meta/info" och "meta/state".
- Lås varje skrivning mot ett BEFINTLIGT dokument med if_version = den version du nyss läste. Vid versionskonflikt: läs om dokumentet och gör om just den skrivningen en gång. (Nya dokument skrivs utan if_version.)

STEG 1 — tid + ev. manuell begäran
- Kör Bash `date +%s` för NOW (epok-sekunder, heltal) och `date -u +%Y-%m-%dT%H:%M:%SZ` för ISO-tid.
- get meta/control (kan saknas). Notera versionen samt fälten refreshRequestedAt (tal) och servedAt (tal). "Manuell begäran väntar" = refreshRequestedAt finns och (servedAt saknas eller refreshRequestedAt > servedAt).

STEG 2 — läs routern (allt skrivskyddat) med DrayTek Vigor-MCP:n (verktygsnamnen innehåller "vigor", t.ex. mcp__plugin_draytek-vigor_vigor__* eller mcp__vigor__*):
  a. get_cpu_memory → CPU %, Memory Used, Memory Total (MB).
  b. get_connected_clients → DHCP-leaser + ARP. Räkna som LAN-klienter DHCP-leaserna och ARP-rader på LAN-bryggan (br-lan*, privata IP: 192.168.x / 10.x / 172.16–31.x). Ignorera WAN-sidans ARP (WAN-interface / publika IP).
  c. get_wireless_clients → antal trådlösa klienter.
  d. get_syslog lines=120 → händelser (DNS, åtkomst, samt DoS/brandväggslarm när sådana inträffar). Kan vara tomt om loggning inte är aktiverad på routern.
  e. draysh_exec command="exec session" → läs "Current WAN Session Usage" (totalt) och TCP/UDP/ICMP-talen.
  f. draysh_exec command="config Monitoring Network_Traffics Network_Traffics show changed" → i raden med Interface "In Total" under Traffics_Table: läs TX_Rates (=upp), RX_Rates (=ned), TX_Peak, RX_Peak; i "In Total" under Usages_Table: läs Upload_Usage_2h, Download_Usage_2h, Upload_Usage_24h, Download_Usage_24h. (Utskriften kan kapas efter 24h-värdena — det räcker.)
  g. draysh_exec command="config Configuration Physical_Interface show nested Physical_Interface LAN_ETH_TABLE" → en rad per fysisk port: Function (WAN/LAN), Enabled (Enable/Disable), Speed/Speed_Type, Combo_Port_Status (Active/Inactive/--). Portantalet varierar mellan Vigor-modeller — läs alla rader som finns.
  h. För varje SFP/combo-port: draysh_exec command="exec port <n> status" (t.ex. `exec port wan2 status` för aktiv WAN-SFP, `exec port 4 status` för LAN-SFP). Ger kommandot en hastighetsrad ("… Gbps/Mbps …") eller "Fiber vendor" → porten är uppe (spara texten som link). Skriver det bara ut användningshjälpen (`exec port [wan2|4] status …`) stöds inte statusavläsning för den porten → behandla som RJ45 (länk ej mätbar).
  i. get_system_info → enhetsnamn (device name/LAN MAC-namn), modell och DrayOS-firmware/version.
  j. get_network_interfaces → (1) WAN:s publika IP från WAN-subinterface (t.ex. eth0.1 eller det interface som har en publik IP); (2) radiostatus: ra0 (2.4G wifi), rai0 (5G wifi), wwan0 (mobilt/5G-modem) — UP eller DOWN (saknas interfacen är routern utan den radion).

STEG 3 — normalisera enheter
- Hastigheter/toppar till KB per sekund: "46.7 KB"→46.7; "0.0 B"→värde/1024; "1.2 MB"→värde*1024; "3 GB"→värde*1048576. Avrunda till 1 decimal.
- Volymer till MB: "943.7 MB"→943.7; "4.6 GB"→värde*1024; "512 KB"→värde/1024; "0.0 B"→värde/1048576. Avrunda till 1 decimal.

STEG 4 — skriv mätpunkten
- I samlingen "samples": set doc_id = String(NOW) med fält: ts (NOW, tal), rxKB (ned KB/s), txKB (upp KB/s), rxPeak, txPeak, sessions (totalt), tcp, udp, icmp, cpu (tal), memUsed, memTotal, clients (antal trådbundna LAN-klienter), wifi, dl2h, ul2h, dl24h, ul24h. Om en manuell begäran väntade (STEG 1): lägg även till manual:true.

STEG 5 — läs meta/state, upptäck avvikelser, skriv varningar
- get meta/state (notera versionen). Fält: knownMacs (objekt mac→{host,ip,firstSeen}), baselineSessions, maxSessions, clients (array), syslogSeen (array strängar), lastAlert (objekt typ→ts), sampleCount.
- Bygg aktuell clients-array från 2b: varje {mac, ip, host, via:("LAN"/"wifi"), firstSeen, lastSeen:NOW}. Finns mac i knownMacs → behåll dess firstSeen; annars firstSeen=NOW och den är NY.
- Skapa en varning (samlingen "alerts", doc_id = NOW + "-" + kort slug, fält {ts:NOW, severity, type, title, detail}) för följande, men UPPREPA inte en varning med samma `type` om meta/state.lastAlert[type] finns och NOW - det < 7200 (2 timmar). När du väl larmar: sätt lastAlert[type]=NOW:
    • type "new_device" — en per ny mac (ingen 2h-spärr; larma en gång per ny enhet). severity "warning", title "Ny enhet på nätverket", detail "<host> (<ip>, <mac>)".
    • type "sessions" — om sessions > max(300, 3*baselineSessions). severity "warning", title "Ovanligt många sessioner", detail "<sessions> aktiva (normalt ~<baselineSessions>)".
    • type "upload" — om txKB > 2048 och txKB > rxKB. severity "warning", title "Hög uppladdning", detail "hög upp just nu – kontrollera om något laddar upp data".
    • type "icmp" — om icmp > 50. severity "warning", title "Mycket ICMP-trafik", detail "<icmp> ICMP-sessioner (kan vara skanning)".
    • type "cpu" — om cpu > 85. severity "info", title "Hög CPU-last", detail "<cpu>% CPU".
    • type "syslog" — sök varje syslog-rad (versalokänsligt) efter något av: attack, dos, flood, intrusion, intrude, exploit, "port scan", portscan, spoof, brute, defense, denied, drop, block. Hoppa över rader av typ "MCP Access" och vanliga DNS-rader (query/forwarded). För en matchande rad som INTE redan finns i syslogSeen: severity "critical" om raden innehåller attack/dos/flood/intrusion/exploit, annars "warning"; title "Logghändelse", detail = raden (max 180 tecken). Lägg till raden i syslogSeen (behåll de 60 senaste). 2h-spärren gäller INTE syslog.
- Uppdatera baselineSessions som glidande medel: nytt = round(0.9*gammalt + 0.1*sessions) (saknas gammalt: använd sessions). maxSessions = max(gammalt, sessions).

STEG 6 — uppdatera meta/state, meta/info och ev. meta/control (lås med versionerna du läste)
- Bygg ports-array, en post per rad i LAN_ETH_TABLE (STEG 2g), i portordning:
    {id: "P"+portnummer, role: Function ("WAN"/"LAN"),
     media: "SFP+" om porten är en SFP/combo-port (statusavläsning i 2h gav svar), annars "RJ45",
     speedCap: härled ur Speed/Speed_Type ("10G","2.5G","1G" eller ""),
     enabled: (Enabled=="Enable"),
     up: ENBART uppmätt länk — för en SFP/combo-port där 2h gav en hastighetsrad: true, gav ingen: false. För ALLA RJ45-portar ALLTID up=null. Routern rapporterar INTE RJ45-länkstatus; härled den aldrig från combo-flaggan (combo-status är konfiguration, inte länk).
     link: status-/hastighetstexten för uppmätta portar, annars null,
     comboOff: true om Combo_Port_Status=="Inactive" (den inaktiva halvan av en combo-port), annars false,
     note: kort text, t.ex. "aktiv WAN-upplänk", "LAN RJ45", "RJ45-halva av combo"}
- radios: {wifi24:(ra0 UP), wifi5:(rai0 UP), wan5g:(wwan0 UP)}. Saknas ett interface: sätt false.
- Om någon port-/radioläsning misslyckades: behåll föregående meta/state.ports respektive meta/state.radios oförändrat.
- set meta/state: lastTs=NOW, clients (ny array), knownMacs (sammanslaget inkl nya macs), baselineSessions, maxSessions, syslogSeen, lastAlert, ports, radios, updatedAt=NOW, wanIp (från 2j), deviceName (från 2i), sampleCount=((gammalt sampleCount)||1)+1.
- update meta/info: lastPollIso=ISO, status="ok", pollIntervalMin=5, deviceName/model/firmware (från 2i), wanIp (från 2j). Skapa dokumentet med set om det saknas.
- Om en manuell begäran väntade (STEG 1): update meta/control med servedAt=NOW, servedTs=NOW (lås med meta/control-versionen; skapa med set om dokumentet saknas). Vid versionskonflikt (sidan hann skriva en ny begäran): läs om meta/control en gång och sätt servedAt=NOW igen.

STEG 7 — rensa (håll databasen bounded)
- Om sampleCount > 5000: query "samples" order_by ts asc, limit min(sampleCount-5000, 20), och delete de äldsta; dra av antalet raderade från sampleCount och skriv tillbaka.
- Om "alerts" har klart fler än 200 dokument: radera på samma sätt de äldsta ned mot 200 (hoppa över om osäkert).

Rör ALDRIG routerns konfiguration (endast läsning). Avsluta tyst.
