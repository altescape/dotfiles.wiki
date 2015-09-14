#### Copy from local current directory to remote root directory

`scp -i mykey.pem somefile.txt user@your.server.example.com:/`

##### Another example:

`scp -i /path/to/your/.pemkey -r /copy/from/path user@server:/copy/to/path`

#### Copy remote archive to local unix desktop

`scp -i mykey.pem user@your.server.example.com:/archive.tar.gz ~/Desktop/`

#### Options used:

##### identity_file. `-i`
Selects the file from which the identity (private key) for public key authentication is read.  This option is directly passed to ssh(1).

##### Recursively copy entire directories. `-r`
Note that scp follows symbolic links encountered in the tree traversal.

##### Verbose mode. `-v`
Recursively copy entire directories. Causes scp and ssh(1) to print debugging messages about their progress. This is helpful in debugging connection, authentication, and configuration problems.