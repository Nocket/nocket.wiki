Welcome to the nocket wiki!

## Arbeiten mit Branches

Gewünschtes Vorgehen ist hier beschrieben: http://nvie.com/posts/a-successful-git-branching-model/

**tl;dr:**
- Eigenen Branch für neues Feature anlegen
- Feature in angelegtem Branch entwickeln und testen
- Feature Branch in DEV mergen mit dem Parameter "--no-ff“ damit die Historie der lokalen Commits erhalten bleibt.
- DEV testen und abnehmen ;-)
- DEV in MASTER ebenfalls mit „—no-ff“ mergen 
- MASTER mit der neuen Release-Nummer taggen
- Aus MASTER ein Release bauen und veröffentlichen
- in DEV die Release-Nummer erhöhen