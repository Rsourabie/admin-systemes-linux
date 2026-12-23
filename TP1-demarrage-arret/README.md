# TP1 : Démarrage et arrêt d'un système Linux

> Firmware, GRUB2, noyau, initramfs, systemd, journaux et dépannage

**Environnement** : VM `srv-tp`, Ubuntu Server 24.04 LTS (VirtualBox)

## Objectifs

- Identifier le mode de démarrage (BIOS ou UEFI) et la séquence de boot
- Configurer GRUB2 : délai, options du noyau, entrée personnalisée, mot de passe
- Manipuler les cibles systemd (multi-user, rescue, emergency)
- Gérer les services avec `systemctl` et écrire un service personnalisé
- Analyser le démarrage avec `journalctl`, `dmesg` et `systemd-analyze`
- Arrêter proprement, programmer un arrêt et réinitialiser un mot de passe root perdu

## Rappel : la séquence de démarrage

```
Firmware (BIOS/UEFI) → GRUB2 → Noyau (vmlinuz) → initramfs → systemd (PID 1) → cible par défaut
```

---

## Partie 1 : Observer la séquence de démarrage

### 1.1 BIOS ou UEFI ?

```bash
[ -d /sys/firmware/efi ] && echo "Démarrage UEFI" || echo "Démarrage BIOS"
sudo fdisk -l /dev/sda | grep -i 'type'
lsblk -f /dev/sda
```

<!-- ![Mode de démarrage](captures/1-1-bios-uefi.png) -->

**Q1.** _À compléter_

### 1.2 Le noyau et ses paramètres

_À compléter_

### 1.3 Messages du noyau

_À compléter_

---

## Partie 2 : Configuration du chargeur GRUB2

_À compléter_

## Partie 3 : Cibles systemd

_À compléter_

## Partie 4 : Gestion des services

_À compléter_

## Partie 5 : Journaux et analyse du démarrage

_À compléter_

## Partie 6 : Arrêt, redémarrage et dépannage

_À compléter_

---

## Ce que j'ai appris

_À compléter en fin de TP_
