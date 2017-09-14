# Befehl: Sleep

## Beschreibung
**Sleep** ist dafür gedacht, eine Wartezeit im Skript zu ermöglichen.

## Syntax
sleep &lt;Wartezeit in Sekunden&gt;;  
oder   
wait &lt;Wartezeit in Sekunden&gt;;

## Beispiel
Um z.B zwei Messages um 5 Sekunden versetzt einblenden zu können:    
```
message Hallo Welt;    
sleep 5;   
message Nocheinmal hallo;
```