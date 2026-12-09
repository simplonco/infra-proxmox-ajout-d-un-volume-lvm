---
title: "Proxmox - Ajout d'un volume LVM"
description: "Ajoute un disque dur à Proxmox et configure-le avec LVM en volume logique thin-pool"
show_toc: true
---

## Introduction

Dans cette ressource, tu vas gérer l'ajout d'un disque dur et le configurer avec la méthode LVM.  
On part du principe que tu as déjà une installation de Proxmox existante.

![](images/logo-proxmox.jpg)

## 🎯 Objectifs

- ✅ Configurer Proxmox
- ✅ Gérer l'ajout de disque dur par une méthode LVM

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Proxmox - Ajout et montage d'un disque dur"](https://simplonco.github.io/infra-proxmox-ajout-et-montage-d-un-disque-dur/)

## 📚 Information sur les espaces de stockage

### 📌 Configuration des espaces de stockage du datacenter

Pour chaque espace de stockage, il faut indiquer ce qu'il peut contenir.  
Il faut aller dans **Datacenter** --> **Storage** --> **Add** puis aller dans **Content** (on double-clique) pour avoir le détail du contenu (colonne 1 du tableau ci-dessous).  
Lorsque l'on va directement sur le storage, l'affichage des types de données change (colonne 2) selon ce que l'on a sélectionné au niveau du Datacenter.

| Dénomination à partir du Datacenter | Dénomination sur le storage | Type de données stockées |
| --- | --- | --- |
| Disk image | VM Disks | Image de disque dur au format qcow2 de type KVM-Qemu (_Kernel-based Virtual Machine_) |
| ISO image | ISO Images | Image ISO |
| Container template | CT Templates | Template de conteneur au format LXC (_Linux Container_) |
| VZDump backup file | Backups | Fichier de sauvegarde complète de machine VZDump |
| Container | CT Volumes | Autorisé pour stocker des conteneurs de données |
| Snippets | Snippets | Extrait de code |

En shell, on peut retrouver ces infos en allant voir le contenu du fichier `/etc/pve/storage.cfg`.

### 📌 Configuration des serveurs du datacenter

En cliquant sur le premier serveur de VM (`pve` par défaut), on voit plusieurs fonctionnalités à droite.  
Parmi celles-ci on peut trouver :

| Noeud PVE | Rôles |
| --- | --- |
| Summary | Permet de voir les statistiques d'utilisation du serveur (CPU, RAM...). |
| Shell | Permet d'ouvrir un terminal sur le serveur (pas besoin de putty ou un autre connecteur ssh). |
| System | Permet de changer les paramètres réseau, DNS, logs de syslog... |
| Updates | Pour faire les mises à jour serveur. |
| Disks | Permet de voir l'état des disques durs |
| Syslog | Journalisation |

## Mise en œuvre

### ✔️ Prérequis

Pour cette ressource, il est nécessaire de disposer d'une VM Virtualbox sur laquelle Proxmox est installé.  
Voici la configuration :

* RAM : au minimum `4 Go`, dans l'idéal au moins `8 Go`
* Nombre de processeurs : au minimum `1`
* Nombre de cœurs par processeurs : `1`
* Stockage : `1 controleur SATA` et `un disque dur (de type VMDK) de 30 Go (pour le système)`
* L'activation des `VT-x/AMD-v` est faite (virtualisation imbriquée)
* Carte réseau : 1 seule en `bridge`

Bien que n'importe quel mode convienne pour la carte réseau de la VM, il est conseillé de la mettre en mode `bridge`, ce qui te permettra d'interagir directement avec elle à partir de ta machine.  
Si tu la mets en mode `private network`, tu dois avoir une deuxième machine dans le même réseau que Proxmox, qui servira de client.
{:.alert-info}

### 📌 Connexion à Proxmox (rappel)

Tu peux te connecter de 2 manières :

* En CLI (Command-Line Interface : interface en ligne de commande) directement sur la machine
* En GUI (Graphical User Interface : interface graphique utilisateur) dans un navigateur web en se connectant à l'adresse `https://@IP_de_ta_machine:8006/`

### 🔧 Ajout du disque dur

Dans Virtualbox, sur le contrôleur SATA existant, crée 1 disque dur de type `vmdk` de 100 Go.

Les disques durs des VM sont dynamiques, l'espace réel occupé par ces derniers est de quelques dizaines de Mo.  
Attention néanmoins à ne pas remplir cet espace disque si tu n'as pas assez de place sur ta machine hôte.
{:.alert-info}

Démarre la VM, et connecte-toi en GUI avec le compte root.  
Le disque dur ajouté est visible dans `pve` --> `disks` : `/dev/sdc`.

### 🔬 Création du volume logique

En shell, exécute la commande `fdisk -l /dev/sdc` pour voir les informations sur le disque :

```console
root@pve:~# fdisk -l /dev/sdc
Disk /dev/sdc: 100 GiB, 107374182400 bytes, 209715200 sectors
Disk model: VBOX HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

Création du volume physique avec `pvcreate /dev/sdc` :

```console
root@pve:~# pvcreate /dev/sdc
  Physical volume "/dev/sdc" successfully created.
```

Vérification de la création du volume avec `pvdisplay /dev/sdc` :

```console
root@pve:~# pvdisplay /dev/sdc
  "/dev/sdc" is a new physical volume of "100.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/sdc
  VG Name               
  PV Size               100.00 GiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               F00x6D-Ziyu-ACMB-hbYA-n2CR-oF3q-J7sCgf
```

Création du volume group `vg1` avec la commande `vgcreate vg1 /dev/sdc` :

```console
root@pve:~# vgcreate vg1 /dev/sdc
  Volume group "vg1" successfully created
```

Création du volume logique `vl-dd2` avec la commande `lvcreate -n vl-dd2 -L 90G vg1` :

```console
root@pve:~# lvcreate -n vl-dd2 -L 90G vg1
  Logical volume "vl-dd2" created.
```

Le volume logique n'a pas besoin d'être formaté : la conversion en thin-pool efface son contenu, et Proxmox crée ensuite directement les disques des VM dans ce pool, sous forme de volumes logiques. N'exécute donc pas `mkfs.ext4` sur ce volume.
{:.alert-warning}

Conversion du volume logique au format **thin-pool** avec la commande `lvconvert --type thin-pool vg1/vl-dd2` :

```console
root@pve:~# lvconvert --type thin-pool vg1/vl-dd2
  Thin pool volume with chunk size 64.00 KiB can address at most 15.81 TiB of data.
  WARNING: Converting vg1/vl-dd2 to thin pool's data volume with metadata wiping.
  THIS WILL DESTROY CONTENT OF LOGICAL VOLUME (filesystem etc.)
Do you really want to convert vg1/vl-dd2? [y/n]: y
  Converted vg1/vl-dd2 to thin pool.
```

Quelques avantages de la conversion en thin-pool :

* Allocation de stockage à la demande
* Snapshots plus rapides
* Clonage rapide

Tu peux consulter la [référence vers la documentation Proxmox](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_lvm).
{:.alert-info}

Le disque dur de 100 Go est maintenant un thin-pool LVM, prêt à accueillir les disques des VM.

### 🔬 Configuration dans Proxmox

Tu peux voir le volume group et le logical volume dans `pve` --> `disk`.

Pour ajouter le volume logique, va dans `Datacenter` puis `Storage` :

* Clique sur `Add` et sélectionne `LVM-Thin`
* Dans l'onglet `General`, mets les informations suivantes :
  * ID : `lvm2`
  * Volume group : `vg1`
  * Thin Pool : `vl-dd2`
  * Enable : `à cocher`

C'est le paramètre `Content` qui définit ce que le stockage peut contenir. Un stockage LVM-Thin ne propose que `Disk image` (disques de VM) et `Container` (volumes de conteneurs) : il ne peut pas stocker d'images ISO ni de sauvegardes, qui ont besoin d'un système de fichiers.
{:.alert-info}

Tu as monté un disque dur complètement fonctionnel et utilisable pour gérer les VM.  
Il est visible sous `pve` et sous `Datacenter` --> `Storage`.

## ☝️ Résumé

Avec LVM-Thin, le disque n'a pas besoin d'être formaté ni monté sur le système : Proxmox crée directement les disques des VM dans le thin pool.  
On peut tout faire à partir de l'interface web, même exécuter des lignes de commandes.  
Pour voir les disques et les partitions d'une machine, il faut aller dans `pve` (ici la machine) puis `Disk`.  
Les disques durs montés sont visibles dans `Datacenter` --> `Storage` ou directement sur la machine, ici `pve`.  
L'utilisation de LVM et entre autres des volumes logiques `thin pool` est une bonne méthode d'optimisation de la gestion des disques.

## 📝 Quiz

{% capture quiz_data %}
[
  {"question": "On est obligé d'utiliser les thin pool dans la méthode LVM sur Proxmox", "options": ["Vrai", "Faux"], "correct": 1},
  {"question": "Avec la méthode LVM-Thin, on formate le volume logique avec la commande mkfs", "options": ["Vrai", "Faux"], "correct": 1}
]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Installe et configure un disque dur avec la méthode de création LVM.  
Vérifie quels contenus tu peux mettre sur cet espace de stockage et compare-les avec ceux du stockage de type `Directory` créé dans la ressource précédente.

### 🧐 Critères d'acceptation

Ton disque est complètement opérationnel et visible dans Proxmox.
