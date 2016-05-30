
How to start an SFTP server:
```
docker run -d -p 10022:22 -v /home/sftp/store:/server/data -e USERNAME=systemapic -e PASSWORD=REDACTED lerenn/sftp-server
```