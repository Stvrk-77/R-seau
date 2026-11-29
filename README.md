# Laboratoire réseau Linux · NAT et pare-feu

TP sur Rocky Linux autour de l’accès à un service web derrière une VM pare-feu. La documentation décrit le routage entre les interfaces, la redirection d’un port et le contrôle des flux vers le serveur.

## Ce que le TP couvre

- Identifier les interfaces et configurer l’adressage du réseau de test.
- Activer le routage IPv4 et mettre en place la traduction d’adresses et la redirection de TCP 8080.
- Valider l’accès au service web, filtrer ICMP et SSH, puis examiner les journaux.

Le compte rendu du TP suit cette synthèse.

<details>
<summary>Compte rendu du TP</summary>

# 🧠 TP Réseau — Accès externe & firewall Linux

## 🎯 Objectifs
- Apprendre à exposer un service d’une VM vers l’extérieur (port forwarding / bridged).  
- Mettre en place un pare-feu Linux qui filtre et journalise le trafic.  
- Comprendre la notion de DMZ et de routage entre hôte, VM et Internet.  

## 🧩 Phase 1 — Préparer une VM accessible depuis l’extérieur

### Situation de départ

Une VM linux, un serveur web (python par exemple).
Le but : Rendre accessible ce service à son binôme via le LAN de l'école

### Indices

- Réfléchir au **mode réseau VirtualBox** : lequel permet que d’autres machines voient la VM ?
- Si le mode NAT ne suffit pas, que faut-il faire ?
- Qu’est-ce qu’un “port” et comment le rediriger ?
- Sur la machine hôte (Windows/macOS/Linux), il y a une interface “physique” : comment s’assurer que la VM y est visible ?
- Comment tester si le service est bien accessible (outil : navigateur, curl, ping, nmap ?)
- Comment vérifier si la connexion arrive dans la VM (log serveur, netstat, ss ?)

### Résultat attendu
- Le binome peut taper dans son navigateur l’adresse IP LAN de son collegue et voir la page web hébergée dans sa VM.
- Le service est fonctionnel et isolé.


### setup de la vm
On met une carte bridged adapter afin que la vm la VM reçoit une IP sur le réseau de l’école, visible par tout le monde.

## configurer IP statique
sudo nmcli connection modify enp0s3 ipv4.addresses 10.33.72.200/20
sudo nmcli connection modify enp0s3 ipv4.gateway 10.33.79.254
sudo nmcli connection modify enp0s3 ipv4.dns "8.8.8.8"
sudo nmcli connection modify enp0s3 ipv4.method manual


Activer la connexion
sudo nmcli connection up enp0s3


test de connexion :
[Stark@localhost ~]$ python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
10.33.72.85 - - [21/Oct/2025 10:11:03] "GET / HTTP/1.1" 200 -
10.33.72.59 - - [21/Oct/2025 10:11:50] "GET / HTTP/1.1" 200 -
10.33.72.155 - - [21/Oct/2025 10:14:45] "GET / HTTP/1.1" 200 -

# 🧩 Phase 2 — Résultats obtenus (Rocky Linux)

## 🖥️ Environnement

- Machine hôte : Windows (IP LAN : `10.33.72.155`)
- VM Firewall : Rocky Linux 9  
  - `enp0s3` → NAT (réseau externe)  
  - `enp0s8` → Réseau interne “intnet”
- VM Serveur Web : Rocky Linux 9  
  - `enp0s3` → Réseau interne “intnet”

---

## 🔹 Vérification des interfaces sur la VM Firewall

```bash
[Stark@localhost ~]$ ip a
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 192.168.100.1/24 brd 192.168.100.255 scope global enp0s8
```

### Activation du routage IP
[Stark@localhost ~]$ sudo nano /etc/sysctl.conf
# → décommenter ou ajouter :
net.ipv4.ip_forward=1

[Stark@localhost ~]$ sudo sysctl -p
net.ipv4.ip_forward = 1



### Configuration NAT et redirection du port 8080

[Stark@localhost ~]$ sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
[Stark@localhost ~]$ sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 8080 -j DNAT --to-destination 192.168.100.2:8080
[Stark@localhost ~]$ sudo iptables -A FORWARD -p tcp -d 192.168.100.2 --dport 8080 -j ACCEPT


###  Vérification des règles

[Stark@localhost ~]$ sudo iptables -t nat -L -n -v
Chain PREROUTING (policy ACCEPT)
pkts bytes target     prot opt in     out     source               destination
  10   600 DNAT       tcp  --  enp0s3 *       0.0.0.0/0            0.0.0.0/0   tcp dpt:8080 to:192.168.100.2:8080

Chain POSTROUTING (policy ACCEPT)
pkts bytes target     prot opt in     out     source               destination
   0     0 MASQUERADE  all  --  *      enp0s3  0.0.0.0/0            0.0.0.0/0



### Sur la VM Serveur Web

[Stark@WebServer ~]$ ip a
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 192.168.100.2/24 brd 192.168.100.255 scope global enp0s3

[Stark@WebServer ~]$ python3 -m http.server 8080 --bind 0.0.0.0
Serving HTTP on 0.0.0.0 port 8080 ...



PS C:\Users\rodne> curl http://localhost:8080
<!DOCTYPE html>
<html>
<head><title>Index of /</title></head>
<body><h1>Index of /</h1><hr></body>
</html>


###  Ajout de logs et filtrage sur le Firewall

Activation du log :

[Stark@localhost ~]$ sudo iptables -A FORWARD -p tcp --dport 8080 -j LOG --log-prefix "HTTP_CONNEXION: "


### Blocage du ping et du SSH :

[Stark@localhost ~]$ sudo iptables -A INPUT -p icmp -j DROP
[Stark@localhost ~]$ sudo iptables -A INPUT -p tcp --dport 22 -j DROP


Observation des journaux :

[Stark@localhost ~]$ sudo tail -f /var/log/messages
Oct 21 17:35:44 localhost kernel: HTTP_CONNEXION: IN=enp0s3 OUT=enp0s8

</details>
