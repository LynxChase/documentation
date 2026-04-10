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

### Etape 1 

Pour la première étape il faut pour matériel un PC avec deux carte réseaux , une iso de debian , j'utilise une clé USB formater avec ventoy pour pouvoir intaller debian sans interface graphique ,Attention il faut desactiver le secure boot pour pouvoir acceder à ventoy .

### Etape 2 

Je commence l'installation de l'iso debian pour faire un routeur sur qemu kvm .

![commentaire](VM.png)

J'importe l'iso depuis la clé ventoy .

![commentaire](VM1.png)

![commentaire](VM2.png)

![commentaire](VM3.png)

j'ai ajouter un disque et une carte réseau pour mon routeur

![commentaire](VM4.png)

```bash
# repertoire des sources
cat /etc/apt/sources.list
```

```bash
# recevoir les mises à jour 
 sudo apt update
```

```bash
# installer les mises à jour 
 sudo apt upgrade
```


```bash
# configuration des adresses ip 
 nano  /etc/network/interfaces"
```


