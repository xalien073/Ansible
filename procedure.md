For WSL:

sudo add-apt-repository --yes --update ppa:ansible/ansible

sudo apt install -y ansible

Running sudo dpkg --configure -a is exactly what should be done to recover from interrupted or broken installs.

sudo dpkg --configure -a

ansible --version
Output:
ansible [core 2.16.6]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/home/phoenix03/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/phoenix03/.local/lib/python3.10/site-packages/ansible
  ansible collection location = /home/phoenix03/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/phoenix03/.local/bin/ansible
  python version = 3.10.12 (main, May 27 2025, 17:12:29) [GCC 11.4.0] (/usr/bin/python3)
  jinja version = 3.1.3
  libyaml = True

