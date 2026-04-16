# Mise en place d'un routeur avec linux debian

Ce document décrit l'installation d'un routeur IPv4 avec Debian.

Le routeur fornis les fonctionnalités suivantes:
- DHCP
- DNS
- Firewall
- NAT


```bash
# exemple
ls -l
```



![commentaire](screenshot1.png)


## Mise en place

### Etape 1 prerequis 

Pour la première étape il faut pour matériel un PC avec deux carte réseaux , une iso de debian ou une machine pour virtualiser.

### Etape 2 Installation de débian

Je commence l'installation de l'iso debian avec le logiciel de virtualisation qemu kvm .

![commentaire](VM.png)

![commentaire](VM1.png)

![commentaire](VM2.png)

![commentaire](VM3.png)

![commentaire](VM4.png)

j'ai ajouter une carte réseau pour q'une carte s'occupe de réseau Wan et l'autre du réseau Lan

![commentaire](VM5.png)

![commentaire](VM5,5.png)

![commentaire](VM6.png)

![commentaire](VM7.png)

![commentaire](VM8.png)

![commentaire](VM9.png)

![commentaire](VM10.png)

![commentaire](VM11.png)

![commentaire](VM12.png)

![commentaire](VM13.png)

![commentaire](VM14.png)

![commentaire](VM15.png)

![commentaire](VM16.png)

![commentaire](VM17.png)

![commentaire](VM18.png)

![commentaire](VM19.png)

![commentaire](VM20.png)

![commentaire](VM21.png)

il faut appliquer les changement du disque

![commentaire](VM22.png)

![commentaire](VM23.png)

![commentaire](VM24.png)

![commentaire](VM25.png)

![commentaire](VM26.png)

![commentaire](VM27.png)

![commentaire](VM28.png)

![commentaire](VM30.png)


### Etape 3 configuration du DHCP

pour tester le dhcp il faut configurer une autre machine debian , je ne vous montre pas l'intallation , c'est une machine débian graphique qui servira de client .

![commentaire](VM31.png)

J'ai finis l'instalation du client debian le router est réseau nat et le client aussi 

```bash
# repertoire des sources
nano /etc/apt/sources.list
```

je vais dans le répertoire source car il recherhe les mises à jour dans le dossier , je dois retirer l'iso sinon les mises sont impossible à réaliser car il recherche dans l'iso en premier , je met un # devant pour le mettre en commentaire .

![commentaire](VM32.png)


```bash
# recevoir les mises à jour 
 sudo apt update
```

```bash
# installer les mises à jour 
 sudo apt upgrade
```

![commentaire](VM33.png)

je vais sur le routeur je met une carte en réseau private et une carte en réseau nat

![commentaire](VM34.png)

![commentaire](VM35.png)

pour renommer une carte réseau carte réseau il faut créer un fichier dans /etc/systemd/network/10-persistent-net_lan.link :
```bash
[Match]
MACAddress=52:54:00:da:F1:73

[Link]
Name=lan
```

```bash
# installer dnsmasq
 sudo apt dnsmasq
```


```bash
# installer mc
 sudo apt install mc
```


```bash
# installer dnsmasq
 sudo apt dnsmasq
```

```bash
# activer dnsmasq
 sudo systemstl enable dnsmasq
```

```bash
# savoir si dnsmasq est actif
 sudo systemstl status dnsmasq
```

```bash
#deplacer le fiche de configuration
mv /etc/dnsmasq.conf  /etc/dnsmasq.conf.ori
```

```bash
#Configuration du dgvp
nano /etc/dnsmasq.conf  
```

![commentaire](VM40.png)



```bash
# configuration des adresses ip 
 nano  /etc/network/interfaces"
```

voici l'interface paramètrer 

![commentaire](VM36.png)

### Etape 4 Le serveur DNS

```bash
# indiquer le serveur dns
nano /etc/resolv.conf
```

![commentaire](VM38.png)


```bash
# indiquer le status de l'ip forward
cat /proc/sys/net/ipv4/ip_forward
```

```bash
# l'ip forward actif
sysctl net.ipv4.ip_forward=1
```

```bash
# l'ip forward inactivf
sysctl net.ipv4.ip_forward=0
```


```bash
# indiquer l'addresse du serveur dns
nano  /etc/dnsmasq-dns.conf 
```


![commentaire](VM37.png)



```bash
# Installer ufw (set pour régler le firewall)
sudo apt install ufw
```
 
 ```bash
# activer ufw 
sudo ufw enable
```

 ```bash
# désactiver ufw 
sudo ufw enable
```

 ```bash
# regles ufw 
nano /etc/ufw/before.rules
```


![commentaire](VM39.png)



```bash
#connaitre les régles active sur ufw 
sudo   ufw status verbose
```

 ```bash
#autorise le dns sur firewall 
sudo   ufw allow 53/tcp
```

```bash
#autorise l'accés internet sur firewall 
sudo   ufw default allow outgoing
```