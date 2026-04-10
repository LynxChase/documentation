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


