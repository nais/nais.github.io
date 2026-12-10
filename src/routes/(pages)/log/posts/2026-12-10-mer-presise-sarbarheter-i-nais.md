---
title: "Mer presise sårbarheter i Nais 🔍"
date: 2026-12-10T10:00:00+01:00
author: Youssef Bel Mekki
tags: [security, vulnerabilities, console, cli]
layout: log
---

## Hva vi har endret 🎄

Console og Nais CLI viser nå sårbarheter fra **Trivy** i stedet for **Dependency-Track**.

Dependency-Track samlet funn fra flere databaser og viste alt som minst én av dem meldte. Sa en generell database at en versjon var sårbar, ble det et funn, _selv om leverandøren av pakken hadde meldt at feilen var rettet_. Trivy legger leverandørenes egne sikkerhetsmeldinger til grunn.

Debian, Alpine og andre retter ofte sikkerhetsfeil i sin egen versjon av en pakke _uten å endre versjonsnummeret_. Trivy vet om slike rettinger, og om sårbarheter leverandøren har vurdert som ikke relevante for sin versjon.

## Hva betyr dette for deg? 💡

- **Færre funn** for feil leverandøren allerede har rettet.
- Du ser **hvor sannsynlig** det er at en sårbarhet blir utnyttet, og **om den allerede blir det**.
- Hver app og jobb vurderes for seg, også når flere bruker samme image.
- Vurderingene dere har gjort, er tatt med.
- Historikk, MTTR og risikoscore er fjernet fra oversikten.

Vil du følge utviklingen over tid eller sette opp varsler, kan du bruke metrikkene `nais_workload_vulnerabilities` og `nais_workload_vulnerabilities_kev` i for eksempel Grafana.

## Har du varsler på sårbarheter? 🚨

Metrikkene har fått nye labeler, og _varsler som bruker de gamle, slår ikke lenger ut_. Se [veiledningen for sårbarhetsvarsler](https://docs.nais.io/services/vulnerabilities/how-to/alert-on-vulnerabilities/) for hvordan du oppdaterer dem.

## La kodeassistenten rydde for deg 🤖

**Start kodeassistenten din** (for eksempel GitHub Copilot eller Claude Code) **i repoet til appen** du vil rydde i, og koble den til _MCP-serveren i Nais CLI_. Be den så om å _«fikse sårbarhetene i denne appen»_. Assistenten henter funnene for det som faktisk kjører, oppdaterer avhengighetene og kjører testene. _Du ser over endringene og deployer selv._ Etterpå kan assistenten sjekke at det nye imaget er skannet, og hvilke funn som gjenstår.
