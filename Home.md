
#### Lies dir alle Einführungsseiten durch bevor du fortfährst.

**Bevor wir mit dem Guide beginnen, musst du die Risiken des 3DS Hacking kennen: JEDES mal, wenn du dein System modifiziert, gibt es ein Risiko für einen NICHT wiederherstellbaren Brick. Diese sind selten, können aber passieren. Also folge ALLEN Anweisungen EXAKT.**

Dieser Guide wurde so entworfen, dass man einen nicht modifizierten 3DS mit normaler Firmware auf eine von arm9loaderhax unterstützte Firmware bringt (dies erlaubt fast vollständige Kontrolle über das Gerät für Dinge, wie das Installieren von Software auf dem Home Menu).

**Es gibt immer noch Verwirrung bei den Usern, was für ein Gerät sie besitzen und wie diese heißen. Guckt auf [dieser](https://github.com/Plailect/Guide/wiki/Device-Info) Seite nach Bildern von den verschiedenen Modellen.**

Dieser Guide funktioniert mit dem New 3DS, Old 3DS(auch die XL-Varianten), und 2DS aus den Regionen EUR, JAP, oder USA, welche auf der Firmware Version 10.7.0 oder darunter sind.

Dieser Guide nutzt arm9loaderhax, die neuste und beste Methode für eine Custom Firmware, welche uns nur nach nur Millisekunden in der Boot-Sequenz fast volle Kontrolle über das System gibt, dies ist ähnlich dem Effekt von BootMii auf der Wii. Dies gibt zahlreiche Vorteile und deshalb wird empfohlen diesen Guide zu benutzt anstatt einen anderen, welcher auf veralteter Software basiert(z.B. menuhax oder rxTools). (Wir nutzen rxTools in dem 9.2.0 Update Guide, weil es nichts anderes gibt, das sehr alte Software Versionen unterstützt.)

Dieser Guide wird dich durch die Schritte einen Zugangspunkt zum Homebrew Launcher zu bekommen, das Gerät auf Firmware 9.2.0 zu downgraden um ARM9-kernel exploits wieder funktionstüchtig zu machen, das Gerät auf Firmware 2.1.0 zu downgraden um die Konsolen-spezifische OTP zu bekommen, die Wiederherstellung auf die Firmware 9.2.0 und zu letzt die Installation von arm9loaderhax + CakesFW / Luma3DS für durchgehenden Homebrew Zugriff auf SysNAND zu bekommen und einer wirklichen Custom Firmware.

**Wenn alles nach Plan verläuft, wirst du nichts an Dateien verlieren und mit allem was du vorher hattest rausgehen(games, NNID, saves, etc werden erhalten bleiben).**

Die Regionen China, Korea, und Taiwan wurden mit der Firmware Version 4.X versand, was nach dem OTP lockout ist, und deshalb ist es *nicht* möglich diese weit genug zu downgraden, um deren OTP zu bekommen oder arm9loaderhax zu benutzen.

Ein großer Teil des Guides besteht aus langwierigen NAND dumps und downgrade Prozessen, deshalb kann der Guide dank des langsamen 3DS Prozessors *mehrere* Stunden in Anspruch nehmen.

C, K, und T Regionen könnten möglicherweise für kurze Zeit auf U, E, oder J wechseln, aber das ist nicht das Ziel dieses Guides.

Dieser Guide wurde von Plailect geschrieben, von mir übersetzt und die Leute drüben auf [#Cakey on Freenode](http://webchat.freenode.net/?channels=%23Cakey) haben die Software erstellt. Guck auf die Credits Seite um die kompletten Credits einzusehen.Dieser Guide würde nicht ohne sie existieren.

Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
