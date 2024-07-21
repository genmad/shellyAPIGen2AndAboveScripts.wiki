## Minimales Leistungslimit

Nur wenn er mindestens diesen Wert erzeugen muss, wird der Wechselrichter aktiviert. <br/>
Andernfalls bleibt der Wechselrichter deaktiviert (gelbe Farbe)<br/>
VORSICHT!: Bei zu niedrigen Werten (z.B. 10 W) besteht die Gefahr, dass Ihr Wechselrichter „blockiert“ und ein Neustart erforderlich wird.<br/>
`Stellen Sie die Mindestleistungsgrenze auf mindestens 45 W ein (für die HMS-1600/1800 Serie verwenden Sie 55 W, für die HMS-2000 Serie 60 W).`<br/>
Niedrigere Werte können Sie auf eigenes Risiko ausprobieren. Wenn Sie Probleme haben, gehen Sie zu den empfohlenen Werten oder höher zurück.<br/>

Als Faustregel gilt: Berechnen Sie 12W für jeden MPPT, den Ihr Wechselrichter hat (z.B. für HM-1500 (2 MPPT) sollte das Minimum 2x12 = 24W sein).<br/>

`Wichtig: Die Mindestleistungsgrenze wird als Prozentsatz an den Wechselrichter weitergegeben. (Für den HM-1500 würden 24W also 1,6% Prozent bedeuten).`<br/>
`LEIDER akzeptiert der Hoymiles nur den ganzzahligen Teil des übermittelten Befehls: Aus 1,6% Prozent wird 1% = 15W! Das ist viel weniger als die erwähnten 24W - es besteht also die Gefahr, dass der Wechselrichter einfriert und neu gestartet werden muss!!!`<br/>

**LÖSUNG:** 
- Berechnen Sie den Mindestwert (Anzahl der MPPTS multipliziert mit 12W), den Ihr Wechselrichter haben muss, z.B. für den HM-1500, 2 MPPT x 12W = 24W.
- Berechnen Sie, was dieser Wert in Prozent für diesen Wechselrichter bedeutet, z.B. für den HM-1500 24W geteilt durch 1500W = 1,6% Prozent.<br/>
- Runden Sie diesen Prozentsatz auf den nächsthöheren ganzzahligen Wert, z.B. 1,6 % sind 2 %.<br/>
- Berechnen Sie den Wattwert auf der Grundlage des neuen Prozentsatzes, z.B. 2% Prozent des HM-1500 ist 2% x 1500 = 30W.<br/>
- Geben Sie anschließend diese Zahl (30 W) als Mindestleistungsgrenze ein (anstelle der ursprünglich berechneten 24 W).

Die rechte Spalte zeigt das empfohlene Minimale Leistungslimit fuer viele Wechselrichter:<br/>
![Minimum Watt Limit Calculation](https://github.com/user-attachments/assets/f2f9c9c5-9033-4aed-b217-51cd3d1f75b8)


## DPL Dynamic Power Limiter

Der DPL sendet Befehle zur Änderung der Leistung als % Prozent - NICHT als Wert!.<br/>
Der DPL übergibt den Wert aber als prozentualen Wert mit gleichkommazahl, rechnet also aus 500W beim HM-1500 33,33% und überträgt die. <br/>
Der Wechselrichter scheint dann aber nur 33% zu verarbeiten.


