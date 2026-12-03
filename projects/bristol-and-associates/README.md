# Bristol & Associates — Malware Incident Response & Digital Forensics

**ZettaCore Technologies | Portfolio Case Study 01**  
**Status:** Completed training-lab scenario; selected activities documented from learner screenshots.  
**Languages:** Spanish / English  
**Focus:** Incident response · Endpoint security · Network-device firmware · Digital evidence handling

> **Scope and integrity note:** Bristol & Associates is a fictional training scenario. This repository distinguishes actions shown as completed in the learner's lab from scenario instructions, recommendations, and steps not evidenced as completed. It is not a real client engagement, production incident, independent forensic examination, or certification of operational competence.

## Project overview / Resumen

### Español
Caso práctico de laboratorio basado en un incidente de malware en un pequeño bufete. El trabajo documentado cubre la identificación de amenazas, priorización conceptual de vulnerabilidades, protección de endpoints Windows, revisión del firmware del router, preservación de evidencias y adquisición de una imagen de disco con registro de cadena de custodia.

### English
A training-lab case study based on a malware incident at a small law firm. The documented work covers threat identification, conceptual vulnerability prioritisation, Windows endpoint protection, router firmware review, evidence preservation, and disk-image acquisition with chain-of-custody documentation.

## Scenario / Escenario

Bristol & Associates is described by the training material as a small law firm with interconnected servers and network devices. The scenario involves malware and the risk of sensitive-data exfiltration. The training material names Impacket, Gamarue (rendered as “Gamarue” in the scenario), and TrickBot.

## Work record / Registro de trabajo

| Area | Evidence-based status |
|---|---|
| Malware/threat scenario | Reviewed in the lab; malware names and exfiltration risk appear in the training screens. |
| Vulnerability severity | A severity-ranking exercise was presented. The screenshots do not independently establish a complete technical CVSS assessment. |
| Windows host firewall | The lab presented a Windows Defender Firewall configuration task. A screenshot of the settings screen was reviewed; do not interpret this as an enterprise-wide deployment. |
| Router firmware | The simulated router interface showed an Advanced > Router Update page and a firmware-update verification exercise. The lab identifies the device as a NETGEAR RAX50. |
| Evidence collection | The case form identifies item 0090-001, a SaberSpeed hard drive, serial BXC-7851-RC77. |
| Chain of custody | The lab form records a 24 July transfer at 10:32 a.m. and a later handover at 3:05 p.m.; see the dedicated document. |
| Forensic image | The learner reported completing the image-destination step using `C:\Evidence\OLI-2024A-0090`. The available screenshot shows the destination dialog and instruction; it does not display a completed hash verification. |
| Final reporting | The lab asked for the next investigative step after malware evidence recovery. Reporting findings to a supervisor and documenting evidence was identified as the appropriate answer; the screenshots do not prove the final submission click. |

## Key artefacts / Artefactos principales

- [Chain-of-custody record / Registro de cadena de custodia](docs/chain-of-custody.md)
- [Evidence register / Inventario de evidencias](docs/evidence-register.csv)
- [Risk and action register / Registro de riesgos y acciones](docs/risk-register.csv)
- [Limitations and next steps / Limitaciones y siguientes pasos](docs/limitations-and-next-steps.md)

## Method and professional considerations / Método y consideraciones profesionales

1. Preserve the original evidence and document every transfer.
2. Use a validated forensic acquisition process and a write blocker where appropriate.
3. Record acquisition tool/version, source and destination identifiers, timestamps, operator, errors, and verification hashes.
4. Calculate and compare cryptographic hashes (for example SHA-256) when the tooling and workflow support it.
5. Keep incident containment and forensic preservation coordinated: isolate affected hosts where authorised, but avoid unnecessary changes to potential evidence.
6. Treat malware names and scenario descriptions as leads, not proof of infection or attribution.

## What this project does not claim / Lo que este proyecto no afirma

- No claim of a real-world breach investigation or client engagement.
- No claim that all company endpoints were actually isolated, scanned, cleaned, or centrally managed.
- No claim that a router firmware image was independently validated or that a production router was updated.
- No claim that a full disk image was independently verified with MD5/SHA-1/SHA-256; no hash value is recorded in the supplied evidence.
- No malware reverse engineering, memory forensics, log correlation, IOC extraction, or root-cause attribution is evidenced.
- No legal conclusion or formal forensic expert opinion is provided.

## Skills demonstrated in the training context / Competencias trabajadas

Incident-response concepts · Windows host firewall concepts · Router administration and firmware awareness · Evidence identification · Chain-of-custody documentation · Forensic disk-imaging workflow · Technical reporting and escalation.

## Portfolio positioning / Posicionamiento profesional

This is an introductory, evidence-led training case study suitable for demonstrating structured thinking and documentation practices for junior SOC, GRC, and digital-forensics pathways. It should be presented as a **training lab**, not professional field experience.

---
**ZettaCore Technologies** · Portfolio Case Study 01
