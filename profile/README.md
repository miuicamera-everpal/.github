## MIUI Camera for the Xiaomi `everpal` family

This organization contains only the repositories required to add MIUI Camera to an AOSP-based ROM for the Redmi Note 11T 5G / Redmi Note 11 5G / Redmi Note 11S 5G / POCO M4 Pro 5G (`evergo` / `evergreen` / `everpal` / `opal`).

It is not a full device tree set. These repositories are intended to be used with your ROM's existing trees.

<table>
<tr>
<td width="65%" valign="top">

### MIUI Camera repositories

* [**MIUI Camera device tree**](https://github.com/MiuiCamera-for-everpal/device_xiaomi_miuicamera-everpal) (`device_xiaomi_miuicamera-everpal`)<br>
  Camera app patches, framework shims, sepolicy, and overlays.
* [**MIUI Camera vendor tree**](https://github.com/MiuiCamera-for-everpal/vendor_xiaomi_miuicamera-everpal) (`vendor_xiaomi_miuicamera-everpal`)<br>
  Prebuilt MIUI Camera APK and camera JNI libraries.

### Base device repositories

* [**Device tree**](https://github.com/MiuiCamera-for-everpal/device_xiaomi_everpal) (`device_xiaomi_everpal`)
* [**Vendor tree**](https://github.com/MiuiCamera-for-everpal/vendor_xiaomi_everpal) (`vendor_xiaomi_everpal`)

### Branches

| Repository | Branch |
| :--- | :--- |
| `device_xiaomi_miuicamera-everpal` | `leica` |
| `vendor_xiaomi_miuicamera-everpal` | `leica` |
| `device_xiaomi_everpal` | `lineage-23.2` |
| `vendor_xiaomi_everpal` | `lineage-23.2` |

</td>
<td width="35%" valign="middle">
  <img width="100%" alt="MIUI Camera for everpal" src="https://raw.githubusercontent.com/MiuiCamera-for-everpal/.github/main/profile/everpal.svg">
</td>
</tr>
</table>

### Integration

```bash
git clone https://github.com/MiuiCamera-for-everpal/device_xiaomi_everpal -b lineage-23.2 device/xiaomi/everpal
git clone https://github.com/MiuiCamera-for-everpal/vendor_xiaomi_everpal -b lineage-23.2 vendor/xiaomi/everpal
git clone https://github.com/MiuiCamera-for-everpal/device_xiaomi_miuicamera-everpal -b leica device/xiaomi/miuicamera-everpal
git clone https://github.com/MiuiCamera-for-everpal/vendor_xiaomi_miuicamera-everpal -b leica vendor/xiaomi/miuicamera-everpal
```

When these four trees are used together, `device/xiaomi/everpal/device.mk` inherits the matching vendor tree and MIUI Camera device tree. No extra product configuration is required.

---

MIUI Camera and its blobs belong to Xiaomi. The device trees are based on the LineageOS project.
