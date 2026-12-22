# Windows ကို Ubuntu 22.04 ပေါ်မှာ VM အနေနဲ့ သုံးနည်း (GNOME Boxes / KVM)

## ရနိုင်ပါတယ်

GNOME Boxes က **QEMU/KVM** ကို အခြေခံပါတယ်။

| Windows version | အခက်အခဲ |
|---|---|
| **Windows 10** (`W10X64-E.MULTi6.RS2.APR2017.iso`) | ရိုးရှင်း — ISO ရွေးပြီး VM ဖန်တီးလိုက်ရုံ |
| **Windows 11** | **UEFI + Secure Boot + TPM 2.0** လိုအပ် — Boxes GUI မှာ TPM switch မပါတော့ XML အနည်းငယ် ပြင်ရတယ် |

### Hardware စစ်ကြည့်ရန်

```bash
grep -c -E '(vmx|svm)' /proc/cpuinfo   # 0 ဖြစ်ရင် BIOS ထဲမှာ VT-x/AMD-V ဖွင့်ရမယ်
ls -l /dev/kvm                         # ရှိရင် KVM အဆင်ပြေပြီ

sudo apt install cpu-checker
kvm-ok
```

> ဒီစက်မှာ `vmx/svm = 24`, `/dev/kvm` ရှိနေပါတယ် — အဆင်သင့်ပါပဲ။

---

## ၁။ Package တပ်ရန်

```bash
sudo apt install gnome-boxes ovmf swtpm-tools
```

> **Flatpak/Flathub version ကို မသုံးပါနဲ့** — TPM emulation မပါတတ်ပါဘူး။ apt version ကိုပဲ သုံးပါ။

### TPM emulator config (Ubuntu 22.04 / `swtpm` 0.6.3 မှတ်စု)

Ubuntu 22.04 ရဲ့ `swtpm` 0.6.3 မှာ `--create-config-files` option မပါပါ (`swtpm_setup: unrecognized option '--create-config-files'`)။

- Config ဖိုင်တွေ ရှိမရှိ စစ်ပါ:
  ```bash
  ls -la ~/.config/swtpm* /etc/swtpm*
  ```
- `/etc/swtpm_setup.conf` နဲ့ `~/.config/swtpm_setup.conf` ထဲမှာ `create_certs_tool` / `.conf` / `.options` path တွေ မှန်နေရင် TPM state ကို တိုက်ရိုက် ဖန်တီးနိုင်ပါတယ်:
  ```bash
  mkdir -p ~/.local/share/swtpm/mytpm
  swtpm_setup --tpm2 --tpm-state ~/.local/share/swtpm/mytpm --createek
  ```

ပြီးရင် **logout/login** သို့မဟုတ် **reboot** လုပ်ပါ။

---

## ၂။ Windows ISO လိုအပ်ပါတယ်

- လက်ရှိ ISO: `W10X64-E.MULTi6.RS2.APR2017.iso` (Windows 10 Enterprise x64, Multi-6, Version 1703 / RS2 — 2017 build ဖြစ်လို့ driver/update အဟောင်းဖြစ်နိုင်တယ်)
- **Valid product key** သို့မဟုတ် KMS/organization activation လိုအပ်ပါတယ် (install မှာ ထည့်မသွင်းရင် grace period အတွင်း ထည့်ရမယ်)

---

## ၃။ Windows 10 (`W10X64-E.MULTi6.RS2.APR2017.iso`) — ရိုးရှင်းသော နည်း

1. GNOME Boxes ဖွင့်ပါ
2. **New** → `W10X64-E.MULTi6.RS2.APR2017.iso` ရွေးပါ
3. RAM ≥ 4 GB, Disk ≥ 64 GB ပေးပါ
4. **Create** → language/edition (Enterprise) ရွေးပြီး installer အတိုင်း ဆက်လုပ်ပါ

TPM/UEFI ပြင်စရာ မလိုပါဘူး။

---

## ၄။ Windows 11 — UEFI + TPM 2.0 ညှိနည်း

### ၄.၁ VM ဖန်တီးပါ

1. Boxes → **New** → Windows 11 ISO ရွေးပါ
2. **Express Install ကို မရွေးပါနဲ့** — Boxes က Win11 ကို Win10 လို့ မှားသိတတ်တယ်
3. RAM **≥ 8 GB**, Disk **≥ 64 GB** (ပိုကောင်းရင် 124 GB) ပေးပါ
4. VM စတက်တာနဲ့ **installer မတပ်ဆင်ခင် ရပ်လိုက်ပါ** —

   ```text
   Installer window ထဲက Close → ၂၀ စက္ကန့်စောင့် → VM ပေါ်မှာ right-click → Force Shutdown
   → Boxes ကို ပိတ်ပြီး ပြန်ဖွင့်ပါ
   ```

### ၄.၂ VM XML config ပြင်ပါ

VM ပေါ်မှာ right-click → **Properties → Advanced → Edit Config (Edit XML)**

**`<os>` ထဲမှာ ဒီ line ထည့်ပါ** —

```xml
<os>
  ...
  <loader readonly="yes" secure="yes" type="pflash">/usr/share/OVMF/OVMF_CODE.secboot.fd</loader>
  ...
</os>
```

OVMF ဖိုင်လမ်းကြောင်း မသေချာရင် —

```bash
find /usr/share -name 'OVMF_CODE.secboot*.fd' 2>/dev/null
```

(Fedora မှာ `/usr/share/edk2/x64/OVMF_CODE.secboot.4m.fd` ဖြစ်တတ်တယ်)

**`<devices>` ထဲမှာ ဒီ block ထည့်ပါ** —

```xml
<devices>
  ...
  <tpm model="tpm-crb">
    <backend type="emulator" version="2.0"/>
  </tpm>
  ...
</devices>
```

Save လုပ်ပြီး **Boxes ကို ပြန်ဖွင့်ပါ**။

### ၄.၃ ISO ပြန်ရွေးပြီး install လုပ်ပါ

Force shutdown လုပ်ခဲ့ရင် ISO ဖယ်သွားတတ်တယ် —

```text
Properties → Devices and Shares → CD/DVD → Select → ISO ပြန်ရွေးပါ
```

ပြီးရင် VM ကို double-click လုပ်ပြီး Windows 11 installer ကို အဆင်ပြေအောင် ဆက်လုပ်ပါ။

UEFI shell ရောက်သွားရင် `exit` လိုက်ပြီး Boot Manager → DVD ကနေ boot လုပ်ပါ။

---

## ၅။ Install ပြီးနောက် (Performance အတွက်)

Windows ထဲမှာ —

| Driver / tool | ရည်ရွယ်ချက် |
|---|---|
| `virtio-win-gt-x64.msi` (VirtIO guest addons) | Disk / Network speed |
| `QxlWddmDod_x64.msi` (QXL-WDDM-DoD) | Screen resolution ပိုကြီးရအောင် |
| `spice-vdagent-x64.msi` | Clipboard sharing + auto-resize |

Install ပြီးရင် VM ကို **restart** လုပ်ပါ။

### RDP နည်း (Windows 10 Enterprise မှာ ရပါတယ်)

```text
Windows Settings → System → Remote Desktop → On
```

ပြီးရင် Linux မှာ **GNOME Connections** နဲ့ VM ကို RDP ချိတ်ပါ။  
**Windows Home မှာ RDP server မပါပါဘူး** — Boxes + SPICE ကိုပဲ သုံးရမယ်။

---

## ၆။ သတိပြုရမယ့် အချက်များ

- UEFI-based VM ဆိုရင် **online snapshot မလုပ်နိုင်ပါ** — power off လုပ်ထားမှ snapshot ယူလို့ရတယ်
- SPICE display က CPU load များရင် ရပ်တတ်တယ် — RDP က ပိုတည်ငြိမ်တယ်
- Boxes GUI မှာ TPM toggle မရှိသေးတော့ XML ပြင်ရတာ မဖြစ်မနေပါ
- VirtualBox နဲ့ ယှဉ်ရင် KVM က kernel update ဒဏ်ကို ပိုခံနိုင်တယ် (`vboxdrv` module ပြန်ဆောက်စရာ မလို)
- `W10X64-E.MULTi6.RS2.APR2017.iso` က 2017 build ဖြစ်လို့ network/display driver အတွက် `virtio-win` ISO ကို CD/DVD အဖြစ် ထပ်တွဲပြီး driver ထည့်ရန် လိုအပ်နိုင်ပါတယ်

---

## ၇။ တခြားရွေးချယ်စရာ — virt-manager (GUI ကနေ TPM/UEFI ရွေးလို့ရ)

```bash
sudo apt install virt-manager qemu-kvm libvirt-daemon-system
sudo usermod -aG libvirt "$USER"
```

Logout/login လုပ်ပြီး `virt-manager` ဖွင့်ပါ။ VM creation wizard မှာ —

- **Chipset: Q35**
- **Firmware: UEFI (OVMF)**
- **TPM 2.0** ကို add hardware ကနေ ထည့်လို့ရပါတယ်

Boxes ထက် configuration ပိုပြည့်စုံပေမယ့် အနည်းငယ် ပိုရှုပ်ပါတယ်။

---

## အကျဉ်းချုပ် command

```bash
# ၁။ hardware စစ်
grep -c -E '(vmx|svm)' /proc/cpuinfo && ls -l /dev/kvm

# ၂။ install (Ubuntu 22.04 / swtpm 0.6.3)
sudo apt install gnome-boxes ovmf swtpm-tools
mkdir -p ~/.local/share/swtpm/mytpm
swtpm_setup --tpm2 --tpm-state ~/.local/share/swtpm/mytpm --createek
sudo reboot

# ၃။ Windows 11 အတွက် XML ပြင်ရမယ့် အဓိက line
#   <os> ထဲ: <loader readonly="yes" secure="yes" type="pflash">/usr/share/OVMF/OVMF_CODE.secboot.fd</loader>
#   <devices> ထဲ: <tpm model="tpm-crb"><backend type="emulator" version="2.0"/></tpm>

# ၄။ install ပြီးရင် virtio / spice tools တပ်
```

---

## လိုအပ်ချက်များ စစ်ဆေးရန်

```bash
swtpm_setup --version
virt-host-validate qemu 2>/dev/null || sudo virt-host-validate qemu
```