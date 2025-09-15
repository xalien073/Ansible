
ls -al /mnt/c/Users/stden/.ssh

Output:

total 32
drwxrwxrwx 1 phoenix03 phoenix03   512 Aug 16 13:13 .
drwxrwxrwx 1 phoenix03 phoenix03   512 Aug 10 09:53 ..
-rwxrwxrwx 1 phoenix03 phoenix03  3381 Oct  9  2024 id_rsa
-rwxrwxrwx 1 phoenix03 phoenix03   746 Oct  9  2024 id_rsa.pub
-rwxrwxrwx 1 phoenix03 phoenix03 10944 Aug 16 13:13 known_hosts
-rwxrwxrwx 1 phoenix03 phoenix03 10202 Aug 16 12:56 known_hosts.old
phoenix03@DESKTOP-1SCPSGF:/mnt/c/Users/stden/OneDrive/Desktop/Prototype/Veeramalla/ansible-zero-to-hero/Day-02$


mkdir -p ~/.ssh
chmod 700 ~/.ssh


ssh-copy-id -i /mnt/c/Users/stden/.ssh/id_rsa.pub JM@20.44.59.222


cd ~/.ssh
ls -al
cat ~/.ssh/authorized_keys


chmod 600 /mnt/c/Users/stden/.ssh/id_rsa


chmod 700 /mnt/c/Users/stden/.ssh


ls -l /mnt/c/Users/stden/.ssh/id_rsa


ssh -i /mnt/c/Users/stden/.ssh/id_rsa JM@20.44.59.222


Move the key into Linux-side WSL home (/home/phoenix03/.ssh) where permissions actually work:

mkdir -p ~/.ssh
cp /mnt/c/Users/stden/.ssh/id_rsa ~/.ssh/
cp /mnt/c/Users/stden/.ssh/id_rsa.pub ~/.ssh/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub

Now test:

ssh -i ~/.ssh/id_rsa JM@20.44.59.222

This will work because Linux honors those restrictive permissions.


ansible-playbook -i inventory.ini nginx.yml


ansible-playbook -i inventory.ini nginx.yml --ask-become-pass

