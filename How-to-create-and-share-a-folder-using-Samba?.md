How to create and share a folder using Samba?

Creating and sharing a folder using Samba on an Ubuntu Server involves several steps, including installing Samba, configuring the smb.conf file, setting up user authentication, and restarting the Samba service. Here's a step-by-step guide:

* ssh UserName@IPaddress
* Yes
* Password:###########

Install Samba: 

1.Update the package list: <br>
* sudo apt-get update
* sudo apt-get upgrade
* Y

2.Select all and Tab OK<-- <br>
* sudo apt install samba
* Y

3.Config Smaba Share <br>
* sudo nano /etc/samba/smb.conf
* come to end of the cmd screen
* ctrlx
* ls
* cd ..
* ls
* cd ..
* ls

4.List of folders will be appeared. <br>
* cd srv (it is a directory)
* ls
* sudo mkdir samba
* ls
* (Folder appeared as samba)
* cd samba

5.Make a directory <br>
* sudo mkdir share
* ls
* (Folder appeared as samba)
* cd share

6.create a simple text file inside samba <br>
* sudo name TestFile.txt
* Write something inside text file and save
* ls

7.Congfiure Samba to a shared folder <br>
* sudo nano /etc/samba/smb.conf

    [share]
      comment = Ubuntu File Server Share
     path = /srv/samba/share
     browsable = yes
     guest ok = yes
     read only = no
     create mask = 0755
  (Save)
* CTRLx

8.To restart ubuntu server <br> 
* sudo systemctl restart smbd.service nmbd.service

9.AzurePortal <br>
     * Networking
     * AddInbound 139,445
     * AddOutbound 139,445

     * sudo systemctl restart smbd.service nmbd.service

10.How to access the share from local <br>
 Map the Ubuntu server networking Drive in PC
     * Minimize screen and open ThisPC and Map a network Drive

     * \\IPaddress\[share]
        * Give credentials of Ubuntu server and can access the shared folder from Ubuntu. 