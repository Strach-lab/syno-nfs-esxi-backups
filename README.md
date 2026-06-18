# syno-nfs-esxi-backups

> **ESXi 6.0  odzyskiwanie dostępu i backup VM na Synology NAS przez NFS**

Runbook opisuje dwa powiązane zadania wykonane w środowisku produkcyjnym bez wcześniejszej dokumentacji i bez istniejących backupów:

1. Odzyskiwanie hasła root na hoście ESXi 6.0
2. Backup wszystkich VM na Synology NAS przez NFS przy użyciu `vmkfstools`

---

## Środowisko


| Komponent       | Szczegóły                               |
| --------------- | ----------------------------------------- |
| Hypervisor      | VMware ESXi 6.0                           |
| Serwer fizyczny | Dell PowerEdge R510                       |
| NAS             | Synology RS422+                           |
| Protokół      | NFS v3                                    |
| Liczba VM       | 5 (mix Windows Server 2008 R2, Windows 7) |

---

## Część 1  Odzyskiwanie hasła root ESXi 6.0

### Problem

Brak dostępu do hosta ESXi — nieznane hasło root, brak iDRAC credentials, brak dokumentacji środowiska.

### Przyczyna dual partition boot

ESXi przechowuje konfigurację (w tym `/etc/shadow`) na **dwóch naprzemiennych partycjach stanu** (`sda5` i `sda6`). Edycja tylko jednej z nich nie przynosi efektu po restarcie, ponieważ system może zabootować z drugiej.

### Rozwiązanie

**Krok 1 Boot z nośnika zewnętrznego**

Boot z Kali Linux Live (Ventoy USB), montaż obu partycji stanu:

```bash
mkdir -p /mnt/sda5 /mnt/sda6
mount /dev/sda5 /mnt/sda5
mount /dev/sda6 /mnt/sda6
```

**Krok 2 Weryfikacja lokalizacji pliku shadow**

```bash
find /mnt/sda5 -name "shadow" 2>/dev/null
find /mnt/sda6 -name "shadow" 2>/dev/null
```

Typowa ścieżka: `/mnt/sda5/etc/shadow` i `/mnt/sda6/etc/shadow`

**Krok 3 Generowanie nowego hasha hasła**

```bash
python3 -c "import crypt; print(crypt.crypt('NowHaslo123!', crypt.mksalt(crypt.METHOD_SHA512)))"
```

**Krok 4 Edycja `/etc/shadow` na obu partycjach**

```bash
# Backup oryginałów
cp /mnt/sda5/etc/shadow /mnt/sda5/etc/shadow.bak
cp /mnt/sda6/etc/shadow /mnt/sda6/etc/shadow.bak

# Edycja - zastąpienie hasha dla użytkownika root
nano /mnt/sda5/etc/shadow
nano /mnt/sda6/etc/shadow
```

Linia root ma format:

```
root:$6$HASH...:XXXXX:0:99999:7:::
```

Zastąp cały hash nowo wygenerowanym.

**Krok 5 Odmontowanie i restart**

```bash
umount /mnt/sda5
umount /mnt/sda6
reboot
```

**Krok 6 Weryfikacja**

Logowanie przez DCUI (monitor + klawiatura bezpośrednio na serwerze) nowym hasłem. Po potwierdzeniu — logowanie przez vSphere Client / SSH.

### Kluczowy wniosek

> Edytuj **obie partycje** (`sda5` i `sda6`). Pominięcie jednej spowoduje, że po kolejnym restarcie ESXi może zabootować ze "starej" partycji i hasło wróci do poprzedniego.

---

## Część 2 Backup VM przez NFS na Synology NAS

### Założenia i kontekst

- Środowisko bez żadnych istniejących backupów
- 5 VM produkcyjnych do zabezpieczenia
- Cel: cold backup przez skopiowanie plików `.vmdk` przy wyłączonych VM

### Konfiguracja NFS na Synology DSM

1. DSM → **Control Panel → File Services → NFS** → Enable NFS
2. Utwórz folder udostępniony (np. `esxi-backups`)
3. Edytuj uprawnienia NFS:
   - Host/IP: `<IP hosta ESXi>`
   - Privilege: `Read/Write`
   - Squash: `No mapping`
   - Zaznacz: `Allow connections from non-privileged ports`

### Montaż NFS na hoście ESXi

SSH do hosta ESXi, następnie:

```bash
# Sprawdzenie dostępnych datastorów
ls /vmfs/volumes/

# Montaż udziału NFS
esxcli storage nfs add \
  --host <IP_SYNOLOGY> \
  --share /volume1/esxi-backups \
  --volume-name synology-backup
```

Weryfikacja:

```bash
esxcli storage nfs list
ls /vmfs/volumes/synology-backup/
```

### Backup VM przy użyciu vmkfstools

Dla każdej VM (po jej wcześniejszym **wyłączeniu**):

```bash
# Przykład dla jednej VM
vmkfstools -i \
  /vmfs/volumes/<DATASTORE>/prod-vm-01/prod-vm-01.vmdk \
  /vmfs/volumes/synology-backup/prod-vm-01/prod-vm-01.vmdk \
  -d thin
```

Flaga `-d thin` zachowuje thin provisioning i znacząco redukuje rozmiar backupu.

### Kolejność i status VM


| VM         | System                         | Status backupu |
| ---------- | ------------------------------ | -------------- |
| prod-vm-01 | Windows Server 2008 R2         | ✅ ukończony  |
| prod-vm-02 | Windows Server (aplikacja ERP) | ✅ ukończony  |
| prod-vm-03 | Windows Server (Symfonia FK)   | ✅ ukończony  |
| prod-vm-04 | Windows 7 (admin)              | ✅ ukończony  |
| prod-vm-05 | Windows 7 (stanowisko)         | ✅ ukończony  |

### Weryfikacja backupu

Po zakończeniu kopiowania sprawdź rozmiar i integralność:

```bash
# Sprawdzenie rozmiaru
du -sh /vmfs/volumes/synology-backup/prod-vm-01/

# Opcjonalnie - vmkfstools inflate aby sprawdzić spójność dysku
vmkfstools --querygeom /vmfs/volumes/synology-backup/prod-vm-01/prod-vm-01.vmdk
```

---

## Wnioski i dobre praktyki

- **Dokumentuj środowisko przed jakąkolwiek pracą** brak dokumentacji znacząco wydłuża każdą operację
- **ESXi dual-partition** zawsze edytuj obie partycje stanu przy ręcznych modyfikacjach systemu
- **Cold backup przez vmkfstools** to skuteczna i szybka metoda dla małych środowisk bez vCenter
- **NFS na Synology** działa stabilnie jako backup target dla ESXi prosto w konfiguracji, niezawodny
- Przed backupem zawsze **wyłącz VM** vmkfstools nie gwarantuje spójności dla działających maszyn

---

## Technologie

`VMware ESXi 6.0` `Dell PowerEdge R510` `Synology NAS` `NFS` `vmkfstools` `Kali Linux` `Bash` `SHA-512`
