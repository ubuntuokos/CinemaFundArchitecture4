# CinemaFundArchitecture4

A CFA4 kiadási tárolója. A letölthető csomagok a
[Releases](https://github.com/ubuntuokos/CinemaFundArchitecture4/releases) oldalon jelennek meg.
**Kiadás még nincs.**

A CFA4 Ubuntu 26.04-re készül, amd64 (x86_64) gépre. Forráskód és fejlesztés:
[CFA4-editor](https://github.com/ubuntuokos/CFA4-editor). Ebben a tárolóban nincs kód és fejlesztés.

## Letöltés és ellenőrzés

Egy kiadásból töltsd le a választott csomagot és a `SHA256SUMS.txt` fájlt ugyanabba a mappába,
majd ott futtasd:

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

A letöltött fájl neve mellett `OK` kell álljon. Ha `FAILED`, vagy a parancs azt írja, hogy egy
fájlt sem ellenőrzött, ne telepítsd.

## Telepítés `.deb` csomagból

A `<verzió>` helyére a letöltött fájl verziószáma kerül.

```bash
sudo apt install ./cfa4-<verzió>-linux-x86_64.deb
```

## Telepítés `tar.gz` csomagból

```bash
tar -xzf cfa4-<verzió>-linux-x86_64.tar.gz
cd cfa4-<verzió>-linux-x86_64
./install.sh
```

Ez a saját felhasználód alá telepít (`~/.local`), rendszergazdai jog nélkül. Minden felhasználónak:
`sudo ./install.sh --prefix /usr/local`. Ha a `cfa4` parancs nem található a terminálban, vedd fel a
`~/.local/bin` mappát a `PATH` változóba.

## Hibabejelentés

A hibákat a [CFA4-editor issue-i közé](https://github.com/ubuntuokos/CFA4-editor/issues) írd.
