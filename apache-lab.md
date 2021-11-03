Linux Command (CentOS)

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

`realm list`

You should now find the linux server name in the server list in AD->Computers section

Now you can log on from a workstation using AD credentials

`ssh [userid]@[domain]@[server name]`

example  ssh alice@alexander.local@web02-alexander
