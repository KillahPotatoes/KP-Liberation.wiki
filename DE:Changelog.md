### 0.955 (24 Juni 2017)
* Hinzugefügt: Kleinere dekorative Dinge für die Bauliste.
* Hinzugefügt: Ausnahme für TFAR Items aus der 1.0 Beta. (dort ist es `TFAR_` und nicht `tf_` in den classnames)
* Hinzugefügt: Malden missionsdatei. Danke an [Applejakerie](https://github.com/Applejakerie).
* Update: Deutsche Tutorial Texte. Danke an [madpat3](https://github.com/madpat3).
* Optimiert: Jets aus den Kampfgruppen genommen, damit sie nicht mehr am Boden spawnen. Sie tauchen aber weiterhin fliegend bei hoher Aggressivität auf.
* Optimiert: Code für die Recycle Aktion. Geändert von `distance` zu `distance2D` um Probleme mit z.B. den Flughafenlichtmasten zu beheben.
* Optimiert: Helipads werden nun autoamtisch Zeus hinzugefügt. Dadurch kann der Commander sie entfernen, da sie nicht recycled werden können.
* Fixed: Produktions- und Logistikübersicht war nicht nutzbar in normaler UI Skalierung.
* Fixed: Das RHS "Mk.V SOC" Boot hatte keine Recycle Aktion aufgrund der angebrachten statischen Waffen.

### 0.954 (19 Juni 2017)
* Hinzugefügt: Kleinere dekorative Dinge für die Bauliste.
* Hinzugefügt: Transportkonfigurationen für die unbewaffneten Blackfish Varianten. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Produktionsübersicht beinhaltet nun einen Farbcode abhängig von der aktuellen Produktion.
* Optimiert: Kleinere Änderungen in der save_manager.sqf bezüglich Objektplatzierung.
* Optimiert: Produktionsinterval ein wenig erhöht.
* Optimiert: ACE Serverconfig aktualisiert.
* Fixed: UAVs zählten zu Heli/Jet Anzahl bezüglich der freien Plätze.
* Fixed: SDV fehlte im Boote Array, um es über Wasser platzieren zu können.
* Fixed: H-Barrieren Classname vom geschützten zum öffentlichen geändert.

### 0.953 (12 Juni 2017)
* Hinzugefügt: Mausradaktion, um die Ressourcen im Lager zu sortieren.
* Update: Italienische Übersetzung. Danke an [k4s0](https://github.com/k4s0)
* Update: Deutsche Übersetzung. (ein paar Umlaute)
* Optimiert: Geschütze können nun auch auf und in Gebäuden platziert werden.
* Optimiert: Objekte, welche kostenlos gebaut werden können, können nun auch ohne Recycling Gebäude abgerissen werden.
* Optimiert: Debug Nachrichten.
* Optimiert: Blackfish nun zu allen Presets hinzugefügt, da er auch bereits überall als freischaltbares Fahrzeug eingetragen war.
* Optimiert: Nochmal kleine Anpassungen beim platzieren der Objekte aus dem Savegame. Leider immer noch keine einwandfreie Platzierung von vor allem H-Barrieren.
* Fixed: Fehler im Produktionsdialog aufgrund einer falsch eingetragenen globalen Variable.
* Fixed: Die letzten 2 Einträge im "Support Tab" des Baumenüs waren nicht sichtbar.

### 0.952 (4 Juni 2017)
* Hinzugefügt: Mausradaktion zum schieben von Ressourcenkisten.
* Hinzugefügt: Weitere Transportkonfigurationen für einige Fahrzeuge. Danke an [ChiefOwens](https://github.com/ChiefOwens)
* Hinzugefügt: Einige RHS Fahrzeuge zu allen Presets.
* Hinzugefügt: Mehr baubare Lichtquellen für die FOBs. Danke an [Reckulation](https://www.killahpotatoes.de/index.php?user/130-reckulation/)
* Hinzugefügt: [Entwicklungs mission.sqm](https://github.com/Wyqer/kp_liberation/wiki/EN:Devkit) für Leute, die Liberation auf andere Karten portieren wollen.
* Entfernt: Ein paar unnützer Krimskrams von den selbstplatzierten Feindbasen. Dies sollte die Performance ein klein wenig verbessern.
* Optimiert: Startzeiten (Uhrzeit) der Missionen angeglichen.
* Optimiert: Snychronisationszeiten für Produktion und Logistic.
* Optimiert: ACE Kompatibilität und Debug Einstellung von `kp_liberation_config.sqf` zu Missionsparametern verschoben.
* Fixed: SDV und Schnellboot verursachten Skriptfehler beim recyclen.
* Fixed: KI Squads wurden nicht gespeichert.
* Fixed: Startfahrzeuge spawnten mit Gegenständen im Inventar.
* Fixed: Seltener Fehler, dass man Kisten, welche man aus einem Ressourcenlager entnommen hatte, nicht slingloaden konnte.

### 0.951 (28 Mai 2017)
* Hinzugefügt: Boote am Heck der USS Freedom als Startfahrzeuge für amphibische Annäherung.
* Hinzugefügt: Transportkonfigurationen für die Guerilla Offroads und Vans.
* Hinzugefügt: Missionsparameter, um das Arsenal entweder völlig ohne Einschränkungen oder gem. dem eingestellten Preset zu nutzen.
* Hinzugefügt: Al Rayak Missionfile.
* Update: Italienische Übersetzung. Danke an [k4s0](https://github.com/k4s0).
* Update: Russische Übersetzung. Danke an [_KOC_](mailto:Constantin.rogozin@ya.ru).
* Optimiert: Synchronisation zwischen Server und Clients nach dem Bau eines Sektorlagers.
* Optimiert: Debug Informationsmeldungen für Produktion und Logistik.
* Optimiert: Kleinere Dinge in den mission.sqm Dateien aller Maps. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Fabriken beginnen nun direkt mit der Produktion von Nachschub, sobald ein Sektorlager gebaut wurde.
* Optimiert: Generelle Synchronisation der Produktions- und Logistikdaten zwischen Server und Clients.
* Optimiert: Ressourcenanzeige im Produktionsmenü zeigt nun auch die genaue Ressourcenmenge, nicht nur die Kistenzahl.
* Optimiert: Produktionsmenü ist nun auch in der Nähe von produzierenden Sektoren verfügbar.
* Optimiert: Das "Prüfen" von Kisten überprüft nun auch intern, ob Slingloading für die Kiste aktiviert ist. Falls nicht, wird es nochmals aktiviert.
* Optimiert: Algorithmus der Logistikverwaltung verbessert bezüglich des Verladeverhaltens.
* Optimiert: Unbewaffnete Fahrzeuge bei Sektorverteidigern entfernt. Werden in Kampfgruppen aber weiterhin als Transporter genutzt.
* Fixed: Feindliche Bereichsmarkierungen hatten eine kleine Verschiebung auf Sahrani.
* Fixed: Intelobjekte (Laptops, Dokumentmappen) sind nicht mehr bei Militärbasen gespawnt.
* Fixed: Einige Lufteinheiten fehlten, da sich durch das ArmA 3 Update einige Classnames geändert hatten. Danke an [madpat3](https://github.com/madpat3) für eine Übersicht der Änderungen.
* Fixed: Produktionsmenü zeigte eine Produktionszeit, obwohl keine Ressource zur Produktion ausgewählt war.
* Fixed: Produktionszeit konnte als Gleitkommazahl dargestellt werden, wenn ein höherer Ressourcenmultiplikator per Parameter eingestellt wurde.
* Fixed: Sahrani Missionsname wurde im Serverbrowser nicht richtig angezeigt.
* Fixed: FOB Container respawnte nicht, wenn er ins Wasser gefallen war.
* Fixed: Es war möglich, einen Logistikauftrag zu erteilen, selbst wenn nicht beide Zielorte festgelegt waren.
* Fixed: Logistikmenü aktualisierte sich nicht, wenn ein Truck zugewiesen oder abgezogen wurde.
* Fixed: Fehler im Serverlog bezüglich nicht zu ladender UI Kontrollen.
* Fixed: Schlauchboot recyclen führte zu Scriptfehlern.
* Fixed: Bei Anzeige der Gesamtressourcen zählte auch im Baumenü die Gesamtressourcenmenge.
* Fixed: Ständige Aktualisierung des Baumenüs.

### 0.95 (22 Mai 2017)
* Hinzugefügt: Neues Ressourcensystem mit Lagerflächen und Ressourcen gebunden an die FOB, wo sie gelagert sind.
* Hinzugefügt: Italienische Übersetzung. Danke an [k4s0](https://github.com/k4s0).
* Hinzugefügt: Option, um die Ausrichtung (direkt nach oben oder am Terrain ausgerichtet) während des bauens zu ändern.
* Hinzugefügt: Mausradaktion, um Zeus wieder mit dem Commander zu synchronisieren.
* Hinzugefügt: Startressourcen werden nach Errichtung der ersten FOB per Fallschirm abgeworfen.
* Hinzugefügt: Mausradaktion, um zwischen der Anzeige lokaler FOB Ressourcen oder der Gesamtressourcen zu wechseln.
* Hinzugefügt: Limitierte Lufteinheiten. Man braucht eine Flugkontrolle in der FOB, um Helipads oder Hangare zu bauen. (welche das Limit für Helis / Jets erhöhen)
* Hinzugefügt: Laden von Loadouts mit geblacklisteten oder nicht gewhitelisteten Items wird unterbunden.
* Hinzugefügt: Wiederverwertung von feindlichen Fahrzeugen implementiert.
* Hinzugefügt: Ressourcen aus Wiederverwertung bemessen sich nun auch am Schaden, verbleibender Munition und Kraftstoff des zu verwertenden Fahrzeugs.
* Hinzugefügt: Produktionssystem für Fabrik- und Stadtsektoren (keine Hauptstädte). Zugang für den Commander, wenn in der Nähe einer FOB.
* Hinzugefügt: Möglichkeit Lagerbereiche in Sektoren zu bauen, wo dann die produzierten Ressourcen bis zur Abholung gelagert werden.
* Hinzugefügt: Möglichkeit Produktionseinrichtungen in Städten zu bauen, um dort Ressourcen zu produzieren.
* Hinzugefügt: Transportkonfigurationen für RHS Trucks und Helikopter. Danke an [Applejakerie](https://github.com/Applejakerie).
* Hinzugefügt: Transportkonfigurationen für zivilie Transporter. Danke an [Applejakerie](https://github.com/Applejakerie).
* Hinzugefügt: Optionales logistik modul für kleinere Gruppen, um ein automatisiertes Logistiksystem für den Commander freizuschalten.
* Hinzugefügt: Missionsparameter zum aktivieren/deaktivieren des Moduls.
* Hinzugefügt: [3cb BAF](https://3cbmod.wordpress.com) Einheiten- und Arsenalpreset. Danke an [ChiefOwens](https://github.com/ChiefOwens).
* Hinzugefügt: DLC Jets zu den meisten Presets.
* Hinzugefügt: Sahrani Missionsdatei. Danke an [Applejakerie](https://github.com/Applejakerie)​ bei der Hilfe mit den OPFOR Points.
* Hinzugefügt: Debug Nachrichtenausgabe im Serverlog. Kann in der `kp_liberation_config.sqf` aktiviert werden (standard deaktiviert)
* Entfernt: Ressourcenlimit System.
* Entfernt: Vanilla preset (wird eh durch die custom.sqf abgedeckt)
* Entfernt: Option für passives Einkommen (passt nicht in das neue Ressourcensystem)
* Entfernt: Option für Munitionsbelohnung bei Fahrzeugzerstörung (passt nicht in das neue Ressourcensystem)
* Entfernt: Strafe für getötete Zivilisten (passt nicht in das neue Ressourcensystem, wird aber noch anders umgesetzt)
* Entfernt: "Overwrite" Funktionalität in der classnames.sqf (wegen dem Preset System. Dient jetzt nur noch als eine Art Linker)
* Entfernt: `gameplay_constants.sqf`
* Entfernt: Munitionskistenspawn bei Militärbasen.
* Entfernt: Chimera Basis auf Karten mit genug Wasser für die Freedom.
* Zusammengefügt: Einstellmöglichkeiten aus der `gameplay_constants.sqf` in die `kp_liberation_config.sqf` aufgenommen und Beschreibungen eingesetzt.
* Update: Spanische Übersetzung. Danke an [regiregi22](https://github.com/regiregi22).
* Update: Englische Tutorial Texte des InGame Tutorials. Danke an [Applejakerie](https://github.com/Applejakerie).
* Ersetzt: Manpower Icon mit einem Nachschub Icon. Danke an [jus61](https://github.com/jus61)​.
* Ersetzt: Alle veralteten `BIS_fnc_MP` mit `remoteExec`.
* Ersetzt: ATLAS LHD mit der USS Freedom. Danke an [Applejakerie](https://github.com/Applejakerie)​ für das platzieren von dekorativen Krams auf dem Träger.
* Optimiert: Blacklist Filterung. Danke an [veteran29](https://github.com/veteran29).
* Optimiert: Initialisierung des Arsenals, wenn die Blacklist genutzt wird. Sollte deutlich die Performance verbessern in dem Zusammenhang.
* Optimiert: Little Birds vom Träger oder Chimera werden nun nicht mehr gespeichert, da sie bei jedem Spielstart gespawnt werden. Sie können auch nicht wiederverwertet werden.
* Optimiert: Name des Savegames passt sich nun automatisch der entsprechenden Karte an. (damit keine manuelle Änderung mehr notwendig, wenn man mehrere Karten gleichzeitig spielt)
* Optimiert: BI Revive System ist nun standardmäßig aktiviert. Spielt jemand mit ACE, muss er eh etwas in der missionfile ändern, so kann er auch direkt diesen Parameter deaktivieren.
* Optimiert: kleine Konfigurationsergänzungen, da ein paar Apex Classnames gefehlt haben. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Bei einem Angriff auf einen Sektor spawnen nun einmalig eine zufällige Zahl von Kisten mit jeweils einer zufälligen Ressource.
* Optimiert: Bessere Kommentierung der Einheitenpresets. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Fahrzeuge mit toter Besatzung können recycled werden.
* Optimiert: Altis missionsdatei bezüglich der Sektoren. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Kleinere Änderungen an der Chimera Base auf Takistan und Taunus. Danke an [Applejakerie](https://github.com/Applejakerie).
* Optimiert: Feindliche Infanterie spawnen nun im Status "sicher" statt "aufmerksam", so dass sie anfangs gehen und nicht wild rumrennen.
* Optimiert: Spawn markierungen für Chimera und Freedom. Jegliche Abhängigkeiten entfernt und durch die neuen Markierungen wird das portieren leichter.
* Fixed: UAV Verbindung war nicht möglich, wenn Operator gestorben war. Danke an [veteran29](https://github.com/veteran29).
* Fixed: Apex Batterien für den Lasermarkierer wurden nicht registriert. Danke an [veteran29](https://github.com/veteran29).
* Fixed: Gegner auf Gebäuden veranstalteten teilweise eine Art "Tanz". Danke an [k4s0](https://github.com/k4s0).
* Fixed: Nicht vanilla Einheiten, welche als Fallschirmjägerverstärkung des Gegners eingetragen waren, hatten... keinen Fallschirm.
* Fixed: Feindliche Flieger sind manchmal am Boden statt in der Luft gespawnt, weshalb es zu Problemen kommen konnte.
* Fixed: ACE Medical Kiste spawnt nun doch mit Inhalt und kann recycled werden.
* Fixed: Slingloading während Kisten im Helikopter eingeladen sind, führte dazu, dass der Helikopter die eingeladenen Kisten anhängen wollte.
* Fixed: Einige der baubaren Fallschirmjägergruppen erschienen ohne Fallschirm auf dem Rücken.

### 0.94 (20 März 2017)
* Hinzugefügt: Tanoa missionfile und Apex Preset.
* Hinzugefügt: Individuelle Chimera Basis für Tanoa. Danke an [jus61](https://github.com/jus61).
* Hinzugefügt: X-Cam-Taunus missionfile.
* Hinzugefügt: Individuelle Chimera Basis für X-Cam-Taunus. Danke an [jus61](https://github.com/jus61).
* Hinzugefügt: Individuelle Chimera Basis für Chernarus. Danke an [Enigma](http://steamcommunity.com/profiles/76561198052767508).
* Hinzugefügt: Arsenal Whitelist Preset System (wechseln via kp_liberation_config.sqf)
    * Blacklist (standard)
    * individuelle Whitelist
    * KP Community Selection
    * RHS USAF
    * RHS USAF mit ACE3
    * RHS USAF mit ACE3 und ACRE2
* Ersetzt: Alte Feindmarker (Ausrufezeichen) mit dynamischen Bereichsmarkierungen.
* Entfernt: Abhängigkeiten im Takistan missionfile.
* Entfernt: Apex Abhängigkeit im Chernarus missionfile.
* Optimiert: Presets
    * custom.sqf ist nun standard.
    * Munitionskosten für Fahrzeuge erhöht, damit sie wertvoller werden.
    * custom.sqf passt sich nun den installierten Mods an.
* Fixed: Little Birds fielen immer ein wenig aus der Luft auf den Träger.
* Fixed: KP Flaggentextur wurde nach dem Laden des Spielstandes nicht übernommen.
* Fixed: Kartenmarkierungsdeaktivierung funktionierte nicht.

### 0.931 (10 März 2017)
* Hinzugefügt: Takistan missionfile.
* Hinzugefügt: Chernarus missionfile.
* Hinzugefügt: RHS Takistan Preset (Wüstentarn)
* Hinzugefügt: RHS Preset (Flecktarn)
* Hinzugefügt: RHS / BW Mod Preset (Flecktarn)
* Fixed: BI Revive Fehler.
* Fixed: Spielstart mit bereits gebauter FOB führte auf Takistan zu Fehlern.

### 0.93 (7 März 2017)
* Hinzugefügt: [tt]kp_liberation_config.sqf[/tt] mit einigen weiteren Einstellmöglichkeiten.
* Hinzugefügt: ACE Unterstützung.
* Hinzugefügt: Kraftstoffverbrauchsscript.
* Hinzugefügt: Preset System um zwischen mehreren Einheitensetting zu wählen.
* Hinzugefügt: [tt]custom.sqf[/tt] im Preset System, welche frei angepasst werden kann.
* Hinzugefügt: Neues BI Revive System. (aktivieren, wenn man ohne ACE spielt)
* Hinzugefügt: Missionsparameter zum deaktivieren aller Kartenmarkierungen aus den "Extended Options".
* Hinzugefügt: Blacklist für gesamtes Arsenal.
* Entfernt: Farooq's Revive System.
* Optimiert: Gruppenorganisation der Spielerslots (Gruppenwechsel über Extended Options funktioniert weiterhin)
* Optimiert: Dateistruktur - mission.sqms vom Scriptteil getrennt, so dass die Mission einfacher auf andere Karten übertragen werden kann.