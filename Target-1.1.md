**cat pippin.small.txt**

Here we can put the phrases we want to be cracked, in this case we know it is Peregrin

**rsmangler --file pippin.small.txt -x 12 -m 9 -p --output pippin.mangled.txt**

We then run rsmangler against pippin.small.txt, with -x 12 being a max of 12 characters and -m 9 being a minimum of 9 characters with -p adding more combinations

**hydra -l peregrin.took -P pippin.mangled.txt ssh:\\\10.0.5.21**

<img width="617" height="318" alt="{7C099C26-9755-430B-8C38-DF1B55EEB470}" src="https://github.com/user-attachments/assets/74e579f1-fe6c-4d90-855f-8972281d0d92" />

Hydra is the tool we use to run the mangled passwords against the website ip which is in the ssh block, and the username which is peregrin.took

<img width="542" height="127" alt="{2EE1BCE8-5F75-415B-B18F-61ECDB4D6778}" src="https://github.com/user-attachments/assets/506b360f-9192-453f-a79b-a3c78d263316" />

We then take the ssh password and ssh into 10.0.5.21 using the password and the username and sudo -i and cat /etc/shadow

<img width="533" height="32" alt="{049F4D3F-107C-446A-B0FA-0943C1A96B7E}" src="https://github.com/user-attachments/assets/6f295d63-1720-4a7d-83aa-0095ad47c99a" />

we then take the ssh hash for each user and copy it into a file. I then used rockyou which is found under /usr/share/wordlists/rockyou.txt and grep all the passwords in there that contain the username of the user, in this case i used galadriel.

<img width="437" height="19" alt="{FAEAE5B3-9D75-4BE5-974F-0C0EDB21F361}" src="https://github.com/user-attachments/assets/f09bb8f0-0db6-4e4e-8b0a-ee87bb8a6cca" />

Here is the command we used the flag -m 1800 because we know it was a SHA512 based on the $6 in the hash.
<img width="666" height="390" alt="{71C22873-0F78-4D09-BDB2-CFC303E85D57}" src="https://github.com/user-attachments/assets/78b56d7d-f767-4092-be93-11bcdedbfce6" />

We can see here that galadriel's ssh hash was cracked


