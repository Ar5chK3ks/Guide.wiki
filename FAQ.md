+ <a name="faq_latestfw" />**Q:** *Ich bin auf der neusten Firmware, ist mein Gerät hackbar?*    
  **A:** Die normale Antwort lautet: "Nein", aber während dieser Guide geschrieben wurde, ist die neuste Version(10.7.0) hackbar, wenn man ein kompatibles Spiel besitzt.

+ <a name="faq_updatecfw" />**Q:** *Wie update ich CakesFW / Luma3DS?*    
  **A:** Normalerweise kopiert man einfach die neuste Version auf die SD Karte und überschreibt die alte, aber die Release Notes jeder Version können noch zusätzliche Anweisungen enthalten.

+ <a name="faq_rednand" />**Q:** *Was ist der Unterschied zwischen RedNAND und EmuNAND?*    
  **A:** RedNAND und EmuNAND sind beide verschiedene Typen von [NAND redirection](http://3dbrew.org/wiki/NAND_Redirection) und es gibt kleine Unterschiede wie sie alles im Hintergrund handhaben. Der größte Vorteil RedNAND über EmuNAND zu benutzen, ist das RedNAND *immer* die kleinste [NAND size](https://github.com/Plailect/Guide/wiki/NAND-Size) des Gerätes nutzt, hierbei ist es egal wie groß der SysNAND-Chip ist. Zum Beispiel: Ein New 3DS nutzer mit einem 1.8GB internen NAND-Chip wird nur 1.2GB für alle RedNAND Backups verwenden müssen.

+ <a name="faq_gatewaysky" />**Q:** *Ich habe von den Flashkarten gehört für die ich bezahlen muss (Gateway, Sky3DS, etc), brauche ich diese?*    
  **A:** Nein. arm9loaderhax ist eine bessere Methode hax zu laden, welche sehr früh in der Boot-Sequenz läuft und eröffnet solche Möglichkeiten, wie eine wahre Custom Firmware.

+ <a name="faq_need" />**Q:** *Was brauche ich für diesen Guide?*    
  **A:** Dieser Guide ist komplett mit kostenloser Software und **(wenn du auf der Firmware 10.6.0 oder 10.7.0 bist)** einem kompatiblen Spiel wie **([Ocarina of Time 3D](http://www.nintendo.com/games/detail/the-legend-of-zelda-ocarina-of-time-3d-3ds) + entweder einem [PowerSaves Pro](http://www.amazon.com/dp/B00IVJ1M7M/) oder einem schon gehackten 3DS)** ODER **([Cubic Ninja](http://www.amazon.com/dp/B004SG211I) (funktioniert ohne Extras))** ODER **([Pokemon Super Mystery Dungeon](http://www.amazon.com/dp/B00YC7DZP4) + entweder einem [PowerSaves Pro](http://www.amazon.com/dp/B00IVJ1M7M/) oder einem schon gehackten 3DS)**    
    *Note: Wenn du ein Spiel für den Homebrew Launcher verwendest, wirst du es auch anstatt browserhax oder menuhax nutzen müssen, wenn du auf Firmware 10.6.0/10.7.0 bist. Nach dem anfänglichen downgrade auf Firmware 9.2.0, brauchst du nicht länger ein Spiel um den Guide zu beenden.*

+ <a name="faq_risky" />**Q:** *Wie riskant ist meine Konsole zu hacken?*    
  **A:** Bricks sind mitlerweile *so gut wie* unmöglich solange man keine Sicherheits-Checks ignoriert oder umgeht.

+ <a name="faq_piracy" />**Q:** *Kann ich raubkopierte Spiele spielen?*    
  **A:** Ja.

+ <a name="faq_piracy_online" />**Q:** *Kann ich raubkopierte Spiele online spielen ohne gebannt zu werden?*    
  **A:** Wenn du die CIA-Datei installierst, wirst du nicht gebannt werden. Nutzt du eine Flashcart ist es möglich gebannt zu werden.

+ <a name="faq_piracy_header" />**Q:** *Brauche ich diese "pirvate header" über die ich gehört habe?*    
  **A:** Diese braucht man nur für Flashcarts, nicht für über CIA-Dateien installierte Spiele.

+ <a name="faq_homebrew" />**Q:** *Kann ich hiermit coolen Homebrews und Emulatoren benutzen?*    
  **A:** Ja! Custom Firmware gibt nicht nur die Möglichkeit den Homebrew Launcher zu benutzen, sondern es gibt dir auch die Möglichkeit alle Firmware Versionen zu hacken, das bedeutet es funktioniert für immer, auch mit Updates.

+ <a name="faq_regionfree" />**Q:** *Kann ich Spiele aus anderen Regionen spielen?*    
  **A:** Luma3DS unterstützt die Region Free Patches, welches dem Nutzer ermöglicht Spiele aus jeder Region zu installieren, ohne einen extra Schritt zu benötigen.

+ <a name="faq_arn2cakes" />**Q:** *Wie wechsel ich von dem alten Guide zu Updated SysNAND + CakesFW / Luma3DS?*    
  **A:** Stelle einfach ein Backup von einem pre-arm9loaderhax SysNAND wieder her und folge dem kompletten Part 5.

+ <a name="faq_updates" />**Q:** *Ist es sicher CFW SysNAND zu updaten?*    
  **A:** Ja, bist du besorgt, kannst du aber warten bis es bestätigt ist, dass es sicher ist.

+ <a name="faq_support" />**Q:** *Wo sollte ich für Support hingehen?*    
  **A:** Für Support, kontaktiere Plailect oder irgendeinen anderen Channel Operator auf [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

+ <a name="faq_le4gbsd" />**Q:** *Kann ich dies mit einer 4GB (oder kleineren) SD Karte machen?*    
  **A:** Du kannst es möglicherweise mit einer 4GB Karte machen, aber kleiner wird schwere, da EmuNAND/RedNAND an sich schon 1GB Platz verbraucht und die Backups ziemlich groß sind. Möglicherweise musst du die SD Karte öfter mit dem PC verbinden um Dateien umher zu schieben, als der Guide dir sagt. Mach dies auf dein eigenes Risiko.

+ <a name="faq_ge128gbsd" />**Q:** *Kann ich eine 128GB (oder größere) SD Karte verwenden?*    
  **A:** Ja, aber manche Nutzer haben Verlangsamungen mit einer SD Karte dieser Größe gemeldet. Auch kann die Karte nicht auf exFAT formatiert genutzt werden, sie muss auf FAT32 formatiert werden.

+ <a name="faq_movesd" />**Q:** *Wie wechsel ich zu einer anderen SD Karte am Ende des Guides?*    
  **A:** Kopier einfach alle Dateien auf die neue SD Karte.

+ <a name="faq_NNID" />**Q:** *Kann ich meine NNID behalten?*    
  **A:** Wenn du mit einer NNID startest und jeden Schritt exakt befolgst, wirst du deine NNID am Ende behalten.

+ <a name="faq_systransfer" />**Q:** *Was ist mit einem System Transfer??*    
  **A:** Sobald man den Guide beendet hat, kann man von und auf einen 3DS oder 2DS, welcher arm9loaderhax installiert hat genau wie eine normale Konsole das System Transfer feature nutzen(man wird alle nicht legitimen Spiele/Themes/DLCs während des Transfers verlieren; Spielstände bleiben, auch wenn man das Spiel verloren hat).

+ <a name="faq_nopc" />**Q:** *Kann ich den Guide auch ohne einen Computer machen (z.B. mit einem Android Gerät)?*    
  **A:** Du wirst möglicherweise bis Part 3 kommen (RedNAND zum laufen bringen). Wie auch immer, Part 4 brauch bis jetzt einen Computer um FBI in der Health & Safety App zu injezieren.

+ <a name="faq_problem" />**Q:** *Hilfe! Etwas schlimmes ist passiert und ich kann nicht mehr booten...*    
  **A:** Bitte guck auf diesen [[Problem Guide|Problembehandlung]].
