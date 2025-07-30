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

### Clone This Repository
```bash
git clone https://github.com/YudhoPatrianto/android_device_xiaomi_selene -b aosp device/xiaomi/selene
git clone https://github.com/YudhoPatrianto/android_vendor_xiaomi_selene -b 13 vendor/xiaomi/selene
git clone https://github.com/YudhoPatrianto/android_kernel_xiaomi_selene -b tiramisu kernel/xiaomi/selene
git clone https://github.com/YudhoPatrianto/hardware_mediatek -b 13 hardware/mediatek
git clone https://github.com/YudhoPatrianto/android_hardware_xiaomi -b 13 hardware/xiaomi
git clone https://github.com/YudhoPatrianto/device_mediatek_sepolicy_vndr -b 13 device/mediatek/sepolicy_vndr
git clone https://github.com/YudhoPatrianto/packages_apps_ImsService -b 13 packages/apps/ImsService
```

### Make append_certs.py to full permission
```bash
chmod 777 device/xiaomi/selene/dtbo/append_certs.py
```

### Building The Custom roms
```bash
source build/envsetup.sh
lunch aosp_selene-userdebug
make bacon -j$(nproc --all)
```
**You Must Waiting The Builds Until Complete**

### Upload Your Build (IF SUCCESS)
```bash
a=$(find out/ -name "*selene*.zip")
curl -s -F "file=@${a}" https://temp.sh/upload
```
**You Will Find Links after completed upload**

