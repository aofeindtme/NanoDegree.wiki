1. Go to https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
2. Download Git and install it
3. Open the terminal and create an SSH Keypair
4. Type `ssh-keygen -t rsa -b 4096 -C "yourname@airbus.com"` Enter
5. Go to `C:\Users\TH-USER\.ssh` and open the `id_rsa.pub` with Notepad or another text editor
6. Copy the complete key and put it into github > Settings > SSH and GPG keys and give it all rights and a name
7. Create with the texteditor a new file put the bellow  inside and save it into `C:\Users\TH-USER\.ssh` named `config` WITHOUT ending
			`Host github.airbus.corp`
			`Port 2222`
1. Go to System > Control Panel and open Advanced System Settings (Local Admin Rights necessary)
2. Find `GIT_SSH` and put `C:\\Windows\\System32\\OpenSSH\\ssh.exe` as value. If the file doesn't exist create a new one.
Check in the terminal of VS Code if everything is well prepared: `ssh -Tv git@github.airbus.corp`