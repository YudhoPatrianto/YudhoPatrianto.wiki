### Make Directory
```bash
mkdir roms
cd roms
```

### Sync The Roms
```bash
repo init -u <links manifest rom> -b <branch-rom>
repo sync -j$(nproc --all) --no-clone-bundle --force-sync
```

