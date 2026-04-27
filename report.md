Byla zneužita zranitelnost SUID programu /usr/bin/syscheck v kombinaci s Path Hijacking. 
Program běžel s efektivním UID root (EUID), ale volal příkaz date bez absolutní cesty, což umožnilo podstrčit vlastní skript. 
Po úpravě proměnné PATH byl spuštěn škodlivý skript s root oprávněními a došlo k vypsání chráněného souboru. 
UID určuje skutečného uživatele, zatímco EUID určuje oprávnění procesu. 
Řešením je používat absolutní cesty a omezit SUID binárky.
