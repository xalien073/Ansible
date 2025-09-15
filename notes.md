Here's how to use Ansible with WSL 2:
Prerequisites:
• Windows 10 with WSL 2 enabled (build 2004 or later)
• A Linux distribution installed within WSL 2 (e.g., Ubuntu)
Installing Ansible:
1. Open a WSL terminal: Search for your installed Linux distribution (e.g., Ubuntu) in the Windows Start menu and launch it.
2. Update package lists:

sudo apt-get update

3. Install dependencies:

sudo apt-get install python3-pip git libffi-dev libssl-dev -y

4. Install Ansible:

pip install --user ansible pywinrm

◦ Using --user ensures installation within your user's environment, avoiding potential permission issues.
Configuring Ansible:
1. Add Ansible to your PATH:
echo 'PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

2. Verify installation:
ansible --version

Using Ansible with Windows Hosts:
1. Enable WinRM on Windows targets:
◦ Open PowerShell as administrator and run:

winrm quickconfig -transport http

2. Create an inventory file:
◦ List your Windows hosts by IP address or hostname.
◦ Example:
[windows_hosts]
server1 ansible_host=192.168.1.100
server2 ansible_host=192.168.1.101
3. Run a simple playbook:
◦ Create a playbook (e.g., test.yml) with a basic task:
YAML
---
- hosts: windows_hosts
  tasks:
    - name: Ping Windows hosts
      win_ping:
        ```


◦ Run the playbook:

ansible-playbook test.yml --connection=winrm

Additional Notes:
• Remember to replace server IP addresses with your actual Windows targets.
• For more complex tasks, refer to Ansible modules specifically designed for Windows management.
• While WSL 2 provides a convenient way to use Ansible on Windows, it's not officially supported for production environments. Consider alternative solutions like dedicated Linux machines for critical deployments.
