## Cyberduck connect to EC2 server
[Video](https://www.youtube.com/watch?v=hd4oL3WIPVM) Setup

Or Notes: (Cyberduck)
* Open Connection -> SFTP
* Copy public DNS address from EC2 console
* Select More options -> .pem file

## SSH to EC2 server (Terminal)
* `chmod 400 ~/path to key`
* `ssh -i my-key-pair.pem ec2-user@ec2-198-51-100-1.compute-1.amazonaws.com`

## LAMP Server on Amazon Linux
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html