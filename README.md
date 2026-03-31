# FreeCAD-to-Slicer

Macro per FreeCAD che esporta i modelli selezionati direttamente nel tuo slicer preferito.

## Caratteristiche

- Esporta in formato STEP (mantiene precisione e nomi dei corpi)
- Apertura automatica dello slicer
- Pulizia automatica dei file temporanei
- Supporto per BambuStudio, PrusaSlicer, Cura, OrcaSlicer

## Installazione

1. Scarica il file `export_to_bambu.FCMacro` dalla cartella `macros/`
2. Copialo nella cartella macro di FreeCAD:
   - Linux: `~/.FreeCAD/Macro/`
3. Configura il percorso del tuo slicer (vedi sotto)

## Configurazione

Apri la macro con un editor di testo e modifica i percorsi:

```python
SLICERS = {
    "BambuStudio": "/home/tuo-user/path/to/BambuStudio.AppImage",
    "PrusaSlicer": "/usr/bin/prusa-slicer",
}
DEFAULT_SLICER = "BambuStudio"
