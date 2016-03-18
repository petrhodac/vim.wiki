# Kurz VIMu

## Ukoly:


### nrpe.cfg
1. Radky 1-9 smazat + editace by email a datum(date)
2. server_port=5666 -> 6666
3. nrpe_user=nagios a nrpe_group=nagios -> s/nagios/nrpe 
4. allowed_hosts 1.1.1.1 -> 10.10.10.10
5. allowed_hosts x10 10.10.10.10-20
6. odkomentovat command[neco] (konec souboru)
7. 145-191 nezajima -> smazat
  
### munin-node.cfg
1. Radky 1-9 smazat + editace by email a datum(date)
2. port=4949 -> 9949
3. ignore_file -> i_file 
4. allow 1.1.1.1 -> 10.10.10.10
5. allow x10 10.10.10.10-20
6. smazat 70+ radek
7. user/group root -> munin 