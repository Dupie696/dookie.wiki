install vscode from the windows store
 <no instructions>

Set the shell to powershell (might be the default)
 <no instructions>

install git
 # winget install --id Git.Git -e --source winget

make a private key
 # ssh-keygen -t ed25519 -C $(hostname) 

enable ssh-agent
# Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"Set-Service -Name ssh-agent -StartupType Manual; Start-Service ssh-agent`"" -Verb RunAs


set ssh-agent to autostart
# Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"Set-Service -Name ssh-agent -StartupType Automatic; Start-Service ssh-agent`"" -Verb RunAs
