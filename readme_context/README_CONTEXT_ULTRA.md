# PROJECT EVIDENCE CONTEXT
PROJECT=target
FILES=44
GENERATED=2026-08-31T01:25:28.652390

## EVIDENCE_POLICY

This context contains repository evidence.
Signals are not guaranteed business features.
Do not infer unsupported functionality.
Prefer explicit files, dependencies and source evidence.
If evidence is insufficient, omit the claim.

## STACK
LANG=JSON,YAML
TECH=Express[low]

## STRUCTURE
ROOTS=rect(36),educacion(6),.gitattributes(1),.github(1)

## KEY_FILES
.github/workflows/readme.yml,rect/Nueva carpeta/agua_emisiones.dbf,rect/Nueva carpeta/agua_lodos_pta.dbf,rect/Nueva carpeta/agua_riles_alcantarillado.dbf,rect/Nueva carpeta/puntual_aire.dbf,rect/Nueva carpeta/rnp_destinatarios.dbf,rect/Nueva carpeta/rnp_generacion_industrial.dbf,rect/Nueva carpeta/rp_destinatario.dbf,rect/Nueva carpeta/rp_generacion.dbf

## CAPABILITY_SIGNALS
Mapas / cartografía [confidence=low]
  mapa [rect/agua_lodos_pta.json:1]
Exportación [confidence=low]
  export [rect/rp_destinatario.json:1]

## DEPLOYMENT_FILES
.github/workflows/readme.yml

## README_RULES

Generate README.md only from repository evidence.
Do not invent features.
Do not invent technologies.
Do not invent endpoints.
Do not invent database tables.
Do not invent environment variables.
Do not invent commands.
Do not infer production architecture from filenames alone.
Treat capability signals as signals, not confirmed features.
Prefer explicit source evidence.
Omit unsupported sections.