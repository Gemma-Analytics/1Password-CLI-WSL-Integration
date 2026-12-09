# Theory
Terraform/Ansible along with other providers need to use 1Password CLI with biometric authentication in order to communicate with 1Password correctly. Unfortunately since your interactive environment is Windows, it can't do this. While you could spin up a virtual box of Linux, that would be tricky and force you to authenticate to 1Password multiple times. In this article, I will guide you through how to pass all the 1Password CLI requests from WSL into Windows, will also transferring any necessary environment variables so that everything correctly functions, as if you were using 1Password from a full native Linux environment.

# Quick Setup
Install 1Password CLI on Windows
```powershell
powershell.exe -NoProfile -Command "winget install --id AgileBits.1Password.CLI --silent --accept-package-agreements --accept-source-agreements"
```
Download the wrapper script from this repo at a pinned commit and check its checksum
```bash
curl -fsSL -o /tmp/op-wsl https://raw.githubusercontent.com/Gemma-Analytics/1Password-CLI-WSL-Integration/2f5add7c7aaa9560acbc41ca9095bbab7fe6da72/op && sha256sum /tmp/op-wsl
```
Expected: `8308c9c2b647709dbeb854e75514f4f8d2e0cfb6ae8e3ff6fa6f2f96d1dbd6d0`. Only if it matches, remove the native CLI and install the wrapper (run in a WSL terminal, `sudo` asks for your password):
```bash
sudo apt remove 1password-cli -y && sudo install -m 755 /tmp/op-wsl /usr/local/bin/op && rm /tmp/op-wsl
```
When the `op` script changes, update the commit and the checksum here, and in the `1password` skill of `Gemma-Analytics/gemma-agentic-toolkit`.

# Prerequisites
Ensure 1password-cli is removed in WSL
```bash
sudo apt remove 1password-cli -y
```
Ensure 1Password CLI is Installed on Windows
```powershell
powershell.exe -NoProfile -Command "winget install --id AgileBits.1Password.CLI --silent --accept-package-agreements --accept-source-agreements"
```

# Windows Authentication Wrapper Script
The wrapper script points all calls from wsl to 1Password CLI to execute your 1Password CLI installation in Windows, and pass all the necessary 1Password environment variables ($OP_) from wsl into Windows for interpretation by op.exe

Create the file `/usr/local/bin/op` and paste the contents of the below script in there
```bash
#!/bin/bash
cd /mnt/c

WIN_USERNAME=$(cmd.exe /c echo %USERNAME% 2>/dev/null | tr -d '\r')
WIN_OP_BASE="/mnt/c/Users/$WIN_USERNAME/AppData/Local/Microsoft/WinGet/Packages"
OP_DIR=$(ls -td "$WIN_OP_BASE"/AgileBits.1Password.CLI* 2>/dev/null | head -n1)

if [ -z "$OP_DIR" ]; then
    echo "[ERROR] Could not find 1Password CLI folder in $WIN_OP_BASE" >&2
    exit 1
fi

mapfile -d '' op_env_vars < <(env -0 | grep -z ^OP_ | cut -z -d= -f1)
export WSLENV="${WSLENV:-}:$(IFS=:; echo "${op_env_vars[*]}")"
exec "$OP_DIR/op.exe" "$@"

```
