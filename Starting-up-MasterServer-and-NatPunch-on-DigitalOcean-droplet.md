If you know another way of doing it, share below.

Legend : 
*M* - master server
*NPT/NP* - Nat punch through
*DO* - digital ocean

## Way 1: Manually starting up 

It is assumed you have a DO account, you made yourself an Ubuntu droplet, and know how to use Putty and FTP to drop files.

1. get mono `sudo apt-get install mono-complete`
2. Create directories for M and NPT in /var/
3. Use FTP and copy the contents of each of them from the repository MasterServer/bin/, same for NPT
3. Navigate to masterserver dir
4. type `screen` to initiate new screen
5. type `mono MasterServer.exe`

press enter enter, whatever

6. press CTR+A, then C it will create a new "window" in the terminal

you can switch between windows by using CTR+A, P (previous), CTR+A, N (next)

7. in the new window navigate to NPT directory and lauch it same way

Done, both should be working. Im no expert, but there are certainly ways to do all of this automatically with scripts so if anyone knows how to, append it below.