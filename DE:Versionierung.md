## Versionierung

### Allgemeine Konvention
Für die Liberation Releases gilt folgende Konvention zur Versionierung:

**X.YYZ**

X -> Generelle Missionsversion

*0 = beta, 1 = Hauptveröffentlichung in Version 1, etc.*

YY -> Feature Version

*von 00 bis 99, größere Implementierungen und Änderungen vorgenommen, Spielstände sind zwischen verschiedenen Feature Versionen in der Regel nicht kompatibel*

Z -> Patch Version

*von nichts bis unendlich, kleine Fehlerbehebungen und Änderungen auf Basis der aktuellen Feature Version, Spielstände sind immer innerhalb einer Feature Version mit den unterschiedlichen Patch Versionen kompatibel*

### Beispiel:
0.951 -> Beta Version mit Feature Version 95 und Patch Version 1

Spielstände dieser Version wären kompatibel mit allen 0.95X Versionen, allerdings nicht mit 0.94X oder 0.96X etc.