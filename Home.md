# Willkommen im poor_mans_fpv_headtracker Wiki!

Der Aufbau soll mit einem Arduino Pro Mini, einer MPU6050 und einem GY271 Kompass erfolgen.
Die ermittelte Lage im Raum wird in ein PPM Signal moduliert welches auf Pin 10 des Arduinos ausgegeben wird.
Dieses Signal wird durch die Lehrerbuchse an der vorhandenen Funkfernsteuerung eingespeist.
Am Empfänger werden dann die zwei Signale für Gier und Nick in die Servos des Gimbals weitergeleitet.



**Was wird benötigt:**

* Funkfernsteuerung welche die Funktion Lehrer über den DSC Anschluss beherrscht.

* Am Empfänger zwei freie Kanäle an welche man die Servos des Gimbals stöpselt.

* Natürlich einen zwei Achs Gimbal mit Servos welcher über die Gier und Nickachse (also links/rechts und hoch/runter) steuern kann.

* Einen Arduino Pro Mini mit 5V/16Mhz

* Einen GY271 Kompasssensor

* Eine MPU6050 (Lage und Beschleunigungsmesser)

* Einige Stiftsockelleisten (sind bei den Arduinos meist mit dabei)

* Einen Taster

* Etwas Litze zum verbinden der Komponenten

* Einen passenden Stecker für den RC Sender. Meine Graupner MX20 Hott hat einen 2 poligen Klinkenstecker. Je nach Hersteller ist der Anschluss allerdings anders aufgebaut.
Was für eine Pinbelegung der Anschluss an der eigenen Funke hat findet man über die Schaubilder auf: https://www.mftech.de/buchsen.htm heraus.


Die Anleitung/Baubericht ist in zwei Kategorien aufgeteilt.
Einmal der Aufbau der Hardware
Zum anderen die Beschreibung wie der Code aufbaut und was er wo überhaupt macht.

Das ist alles bei weitem noch nicht vollständig und wird noch editiert werden wenn ich hier mit meinem Prototyp neue Funktionen implementiert habe.
Es zeigt aber mal wo die Reise hingehen soll.
Viel Spass beim lesen.