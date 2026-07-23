# LinuxLab


<h1> File Permissions </h1>


<h2>Description</h2>
Part of my job is to ensure users on my team are authorized with the appropriate permissions. This helps keep the system secure. 
My task is to examine existing permissions on the file system. I’ll need to determine if the permissions match the authorization that should be given. If they do not match, I’ll need to modify the permissions to authorize the appropriate users and remove any unauthorized access.

<br />


<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Python</b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (21H2)

<h2>Program walk-through:</h2>

<p align="center">
Launch the utility: <br/>
<img src="https://i.imgur.com/BX4uSO2.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Check file and directory details.
<br/>
<img src="https://i.imgur.com/BX4uSO2.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Describe the permissions string :
The 10-character string can be deconstructed to determine who is authorized to access the file and their specific permissions. The characters and what they represent are as follows:
● 1st character: This character is either a d or hyphen (-) and indicates the file type. If it’s
a d, it’s a directory. If it’s a hyphen (-), it’s a regular file.
● 2nd-4th characters: These characters indicate the read (r), write (w), and execute (x)
permissions for the user. When one of these characters is a hyphen (-) instead, it
indicates that this permission is not granted to the user.
● 5th-7th characters: These characters indicate the read (r), write (w), and execute (x)
permissions for the group. When one of these characters is a hyphen (-) instead, it
indicates that this permission is not granted for the group.
● 8th-10th characters: These characters indicate the read (r), write (w), and execute (x)
permissions for other. This owner type consists of all other users on the system apart
from the user and the group. When one of these characters is a hyphen (-) instead, that
indicates that this permission is not granted for other.

<br/>
<br/>
<img src="https://i.imgur.com/ltzXqgZ.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Change file permissions :
The organization determined that the owners of project_k.txt did not need the write permission so I removed it with the chmod command and confirmed it with the ls -la command

<br/>
<img src="https://i.imgur.com/ltzXqgZ.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Change file permissions on a hidden file :
In this situation the only hidden file that i made changes to was .project_x. Both the users and group had the write privilege taken away but I returned the read permission to both as well. I then confirmed this with the ls -la command. 

<br/>
<img src="https://i.imgur.com/ltzXqgZ.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Change directory permissions :
This scenario called for researcher 2 to no longer have the power to execute on the drafts file. I utilized the chmod g -x drafts command and followed up on my work with the ls -la command to ensure the command worked. 

<br/>
<img src="https://i.imgur.com/ShacX2a.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Retrieve 
<br />
<br />
<img src="https://i.imgur.com/ShacX2a.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Summary:
After being presented with multiple permission changes that the organization wanted to enforce. I ensured and double checked that all the decisions needing to be made to the directory went through. All unauthorized access has ceased.  I then documented the changes and informed my supervisor of their completion. 
<br/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
