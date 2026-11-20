# SSH

### Enable the background agent service
Set-Service -Name ssh-agent -StartupType Automatic

### Start the agent running right now
Start-Service ssh-agent

Location: C:\Users\YourName\.ssh\id_ed25519
