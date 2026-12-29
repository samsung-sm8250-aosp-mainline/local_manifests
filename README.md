# r8q

Local manifest for Samsung Galaxy S20 FE 5G (`r8q`) on LineageOS 24.0.

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
rm -rf .repo/local_manifests
git clone https://github.com/samsung-sm8250-aosp-mainline/local_manifests.git -b lineage-24.0 .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
breakfast r8q
mka bacon
```
