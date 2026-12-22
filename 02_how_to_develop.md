# Ubuntu Host + Windows VM (General App Development Workflow)

Python Tkinter, Qt, C++, Rust, Go, Node စတဲ့ stack အမျိုးမျိုးအတွက် **တစ်မျိုးတည်းသော ပုံစံ (General Workflow)** နဲ့ တည်ဆောက်ထားတဲ့ လမ်းညွှန်ဖြစ်ပါတယ်။

---

## အခြေခံ သဘောတရား (Architecture)

```text
[ Ubuntu Host (Source Code) ]  ──(Sync / Shared Folder)──►  [ Windows VM: C:\work (Build/Test) ]
[ Ubuntu Host (~/dist-win)  ]  ◄────(Copy Artifacts)─────  [ Windows VM: C:\out  (.exe / zip) ]
```

* **Source Code ကို Network Drive / Shared Folder ပေါ်မှာ တိုက်ရိုက် မ-compile ပါနဲ့** (File lock, latency, permission error တက်တတ်ပါတယ်)။
* **Shadow Build (Out-of-tree)** ပုံစံကို သုံးပြီး build output/temp ဖိုင်တွေကို VM ရဲ့ `C:\` ပေါ်မှာပဲ ထားပါ။

---

## အဆင့် ၁။ Ubuntu Host ဘက်မှာ Share / Artifact Folder ပြင်ဆင်ပါ (Samba SMB)

Windows VM ကနေ Host ဆီကို အလွယ်ဆုံးနဲ့ အတည်ငြိမ်ဆုံး ချိတ်ဆက်ဖို့ **Samba (SMB)** ကို သုံးပါ။

### ၁.၁ Folder တွေ ဖန်တီးပါ
```bash
mkdir -p ~/distdist-win ~/dist-win
```
* `~/distdist-win` — သင့် project repo တွေ အားလုံး ထားမယ့် နေရာ (Read-only အနေနဲ့ VM ကို ပေးမယ်)
* `~/dist-win` — VM ကနေ ထွက်လာတဲ့ `.exe`, installer, `.zip` တွေ ပြန်သိမ်းမယ့် နေရာ (Read/Write)

### ၁.၂ Samba install လုပ်ပြီး configure လုပ်ပါ
```bash
sudo apt update && sudo apt install -y samba
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

`/etc/samba/smb.conf` ရဲ့ အောက်ဆုံးမှာ အောက်ပါ block ကို ထည့်ပါ (`mr_robot` နေရာမှာ သင့် Ubuntu username ကို ပြောင်းထည့်ပါ) —

```ini
[distdist-win]
   path = /home/mr_robot/distdist-win
   browseable = yes
   read only = yes
   guest ok = no
   valid users = mr_robot

[dist-win]
   path = /home/mr_robot/dist-win
   browseable = yes
   read only = no
   guest ok = no
   valid users = mr_robot
   create mask = 0644
   directory mask = 0755
```

### ၁.၃ Samba password သတ်မှတ်ပြီး service ပြန်စပါ
```bash
sudo smbpasswd -a mr_robot
sudo systemctl restart smbd
```

### ၁.၄ Host IP ကို ကြည့်ထားပါ
```bash
hostname -I
```
*(libvirt/GNOME Boxes default bridge သုံးထားရင် များသောအားဖြင့် `192.168.122.1` ဖြစ်တတ်ပါတယ်)*

---

## အဆင့် ၂။ Windows 10 VM ဘက်မှာ Staging Folder နဲ့ Network Drive ချိတ်ပါ

### ၂.၁ Network Drive အဖြစ် Map လုပ်ပါ
Windows 10 VM ထဲက **PowerShell (သို့) Command Prompt** မှာ အောက်ကအတိုင်း run ပါ (`192.168.122.1` နဲ့ `mr_robot` ကို သင့်တန်ဖိုးနဲ့ အစားထိုးပါ) —

```powershell
# Host ရဲ့ distdist-win ကို Z:\ အဖြစ် ချိတ် (Read-only)
net use Z: \\192.168.122.1\distdist-win /user:mr_robot /persistent:yes

# Host ရဲ့ dist-win ကို Y:\ အဖြစ် ချိတ် (Read/Write)
net use Y: \\192.168.122.1\dist-win /user:mr_robot /persistent:yes
```

*စစ်ဆေးရန်:* File Explorer → This PC ထဲမှာ `Z:\` နဲ့ `Y:\` ပေါ်လာရပါမယ်။

### ၂.၂ Local Build / Staging Folder တွေ ဖန်တီးပါ
```powershell
mkdir C:\work
mkdir C:\out
mkdir C:\scripts
```
* `C:\work\<project>` — Source code ကို `Z:\` ကနေ ကူးပြီး build/test လုပ်မယ့် နေရာ
* `C:\out\<project>` — ထွက်လာတဲ့ `.exe` / installer တွေ စုမယ့် နေရာ

### ၂.၃ General Sync & Build Helper Script ဖန်တီးပါ
`C:\scripts\sync-build.ps1` အဖြစ် အောက်ပါ script ကို သိမ်းထားပါ (Stack မရွေးဘဲ project တိုင်းမှာ သုံးနိုင်ပါတယ်) —

```powershell
param(
    [Parameter(Mandatory=$true)]
    [string]$Project
)

$Src  = "Z:\$Project"
$Work = "C:\work\$Project"
$Out  = "C:\out\$Project"
$Dist = "Y:\$Project"

if (!(Test-Path $Src)) {
    Write-Error "Project မတွေ့ပါ: $Src"
    exit 1
}

Write-Host "==> 1. Syncing $Src -> $Work" -ForegroundColor Cyan
robocopy $Src $Work /MIR /XD .git node_modules __pycache__ build dist .venv target

Write-Host "==> 2. Running build script (if present)" -ForegroundColor Cyan
Push-Location $Work
if (Test-Path ".\scripts\win-build.ps1") {
    powershell -ExecutionPolicy Bypass -File .\scripts\win-build.ps1 -OutDir $Out
} elseif (Test-Path ".\build.bat") {
    cmd /c .\build.bat
} else {
    Write-Warning "scripts\win-build.ps1 သို့မဟုတ် build.bat မတွေ့ပါ — sync ပဲ ပြီးဆုံးပါပြီ။"
}
Pop-Location

if (Test-Path $Out) {
    Write-Host "==> 3. Copying artifacts $Out -> $Dist" -ForegroundColor Cyan
    New-Item -ItemType Directory -Force -Path $Dist | Out-Null
    robocopy $Out $Dist /E
}
```

### ၂.၄ Project တိုင်းအတွက် Standard Entry Point (`scripts\win-build.ps1`)
Project repo တိုင်းမှာ `scripts\win-build.ps1` တစ်ခု ထည့်ထားပြီး သက်ဆိုင်ရာ stack command ကိုပဲ ရေးထားပါ —

* **Python (Tkinter + PyInstaller) ဥပမာ:**
  ```powershell
  param([string]$OutDir = "C:\out\myapp")
  if (!(Test-Path .venv)) { python -m venv .venv }
  .\.venv\Scripts\pip install -r requirements.txt pyinstaller
  .\.venv\Scripts\pyinstaller --onefile --windowed --distpath $OutDir main.py
  ```
* **Qt (C++/CMake) ဥပမာ:**
  ```powershell
  param([string]$OutDir = "C:\out\myqtapp")
  cmake -B build -DCMAKE_BUILD_TYPE=Release
  cmake --build build --config Release
  New-Item -ItemType Directory -Force -Path $OutDir | Out-Null
  Copy-Item build\Release\*.exe $OutDir
  ```

### ၂.၅ အသုံးပြုပုံ
Ubuntu host မှာ code ပြင်ပြီးတိုင်း VM ထဲက PowerShell မှာ ဒီတစ်ကြောင်းတည်း run လိုက်ရုံပါပဲ —
```powershell
powershell -ExecutionPolicy Bypass -File C:\scripts\sync-build.ps1 -Project my_python_app
```
ပြီးရင် Ubuntu host ရဲ့ `~/dist-win/my_python_app/` ထဲမှာ ထွက်လာတဲ့ `.exe` တွေကို တိုက်ရိုက် တွေ့ရပါလိမ့်မယ်။

---

## အဆင့် ၃။ Base Toolchain တပ်ပြီး VM Snapshot ယူထားပါ

### ၃.၁ အခြေခံ Tool တွေ တစ်ခါတည်း တပ်ထားပါ
Windows 10 VM ထဲမှာ သင်သုံးနေကျ tool တွေကို အရင် install လုပ်ပါ —
* Git for Windows
* Python 3.x (PATH ထဲ ထည့်ပါ)
* Qt / CMake / MSVC Build Tools (သို့မဟုတ် MinGW)
* 7-Zip / Notepad++ / လိုအပ်တဲ့ Runtime (VC++ Redistributable)

### ၃.၂ Power Off State မှာ Snapshot ယူပါ
> **သတိပြုရန်:** UEFI-based VM ဖြစ်ရင် online snapshot မရနိုင်ပါ။ Windows 10 VM ကို **Shut down (Power Off)** လုပ်ပြီးမှ snapshot ယူပါ။

* **GNOME Boxes သုံးနေရင်:** VM ပေါ် right-click → **Properties → Snapshots → Create Snapshot** (နာမည်ဥပမာ: `clean-dev-base`)
* **Terminal (`virsh`) ကနေ ယူမယ်ဆိုရင်:**
  ```bash
  virsh snapshot-create-as --domain <vm-name> clean-dev-base "Clean Windows 10 dev base"
  ```

နောက်ပိုင်း VM ထဲမှာ SDK/dependency တွေ ရှုပ်သွားရင် ဒါမှမဟုတ် Windows update ပြဿနာတက်ရင် အဲ့ဒီ `clean-dev-base` snapshot ကို အချိန်မရွေး ပြန်ခေါ် (revert) သုံးနိုင်ပါတယ်။