install vscode from the windows store
```bash
 <no instructions>
```

Set the shell to powershell (might be the default)
```bash
 <no instructions>
```

install git with the Windows Package Manager
```bash
# winget install --id Git.Git -e --source winget
```

make a private key
```bash
# ssh-keygen -t ed25519 -C $(hostname) 
```

enable ssh-agent
```Powershell
# Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"Set-Service -Name ssh-agent -StartupType Manual; Start-Service ssh-agent`"" -Verb RunAs
```

set ssh-agent to autostart
```powershell
# Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"Set-Service -Name ssh-agent -StartupType Automatic; Start-Service ssh-agent`"" -Verb RunAs
```

Add your ssh key to the ssh-agent
```powershell
ssh-add "$HOME\.ssh\id_ed25519"
```
