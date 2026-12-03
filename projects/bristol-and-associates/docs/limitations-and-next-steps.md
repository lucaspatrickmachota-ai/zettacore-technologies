# Limitations and Next Steps / Limitaciones y siguientes pasos

## Evidence boundary / Límite de la evidencia

This portfolio item is based on learner-provided photographs of a fictional training scenario. Some screen text is blurred, partially cropped, or not fully legible. Where a value cannot be read, it is marked as unknown rather than reconstructed.

Este proyecto se basa en fotografías aportadas por el alumno de un escenario formativo ficticio. Parte del texto está borroso, recortado o no resulta completamente legible. Los datos no verificables se marcan como desconocidos en lugar de reconstruirse.

## Completed or learner-confirmed / Completado o confirmado por el alumno

- The learner completed the training project and reported passing it.
- The learner reported completing the forensic image destination step with `C:\Evidence\OLI-2024A-0090`.
- The learner correctly identified “personal devices” as the relevant employee evidence category in a lab question.
- The learner reviewed the router firmware-update interface and the evidence/custody forms.

## Presented, recommended, or not independently verified / Presentado, recomendado o no verificado

- The lab presented Windows host firewall configuration and router firmware verification tasks. The screenshots do not prove a complete fleet-wide rollout.
- The lab scenario described malware containment and remediation, but the available evidence does not establish that every host was isolated, scanned, or cleaned.
- A supervisor escalation and documentation step was identified as the appropriate next step; a final click/submission is not visible.
- No acquisition log, tool version, write-blocker record, source/image hash pair, or SHA-256 value is visible.
- The router update exercise shows the Router Update interface and version-comparison task, but no independently verifiable production change record is available.

## Recommended technical continuation / Continuación técnica recomendada

1. Preserve screenshots and training outputs with filenames, dates, and a short evidence description.
2. For any future hands-on acquisition, record the forensic tool and version, source device details, write-blocker details, destination, start/end time, operator, errors, and image format.
3. Calculate SHA-256 for the source and acquired image where the tool supports it; record both values and confirm they match.
4. Build a host inventory and map each Windows firewall profile and rule to an approved baseline.
5. Review vendor firmware advisories, back up configuration, verify the exact hardware revision, and document rollback before any real router update.
6. For incident response, maintain a timeline, scope affected assets, collect relevant logs, record containment decisions, and escalate through the incident process.
7. Do not publish unredacted personal data or real identifiers. The names and badge identifiers in this case are training-scenario data.

## Learning outcomes / Resultados de aprendizaje

- Separate scenario assumptions from verified observations.
- Preserve uncertainty rather than inventing missing fields.
- Connect technical containment, evidence handling, and governance documentation.
- Communicate scope, status, and limitations clearly.
