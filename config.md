## ~/.cartero/config
Cartero Configuration file and all its options.

### editor
This variable comes by default on and it sets the default editor that cartero will use to edit files inline. i.e. Server & Template commands use it.
```json
"editor" : "vim"
```
### crypto
crypto is yet another default option added to Cartero as a simple way of determine which crypto the Framework will be using to encrypt data across the internet. It is important to notice that we are still not encrypting data on the DB, but we are currently working on possibly bringing this as yet another feature.
```json
"crypto" : "aes",
```
### VeilEvasion
VeilEvasion object is used with VeilEvasion Payload. This data should be set to the users parameters if the VeilEvacion payload is to be used. VeilEvasion supports both local or remote RPC servers and it also supports starting/stoping the services through SSH.

```json
"veilEvasion" : {
  "host" : "192.168.57.184",
  "port" : "4242",
  "path" : "/home/matt/Security/Veil/Veil-Evasion/Veil-Evasion.py",
  "ssh" : true,
  "ssh_user" :  "matt"
},
```

#### Variables
#####**host**
This variable should be the RPC & SSH IP/hostname in which VeilEvasion will be running. (i.e localhost, 127.0.0.1 is also supported)
#####**port**
The port in which the RPC will be running. It is important to notice, that we currently only support ssh_port on 22. Although this could be easily edited.
#####**path**
Full path for the Veil-Evasion.py file.
#####**ssh**
This is a simple true:false
#####**ssh_user**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.

### metasploit
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```json
"metasploit" : {
  "host" : "10.101.50.181",
  "port" : "4567",
  "username" : "msf",
  "password" : "msf",
  "db_name" : "msf",
  "db_user" : "msf",
  "db_pwd" : "",
  "path" : "/usr/local/share/metasploit-framework"
}
```
#### Variables
#####**host**
This variable should be the RPC & SSH IP/hostname in which VeilEvasion will be running. (i.e localhost, 127.0.0.1 is also supported)
#####**port**
The port in which the RPC will be running. It is important to notice, that we currently only support ssh_port on 22. Although this could be easily edited.
#####**username**
This is a simple true:false
#####**password**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.
#####**db_name**
This is a simple true:false
#####**db_user**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.
#####**db_pwd**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.
#####**path**
Full path for the Veil-Evasion.py file.

### beef
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```json
"beef" : {
  "hook"  : "http://172.16.255.128:3000/hook.js",
  "host" : "172.16.255.128",
  "path" : "/usr/local/share/beef",
  "port" : "3000",
  "ssh"  : true,
  "ssh_user" : "root",
  "username" : "beef",
  "password" : "beef"
}
```
#### Variables
#####**hook**
This variable should be the RPC & SSH IP/hostname in which VeilEvasion will be running. (i.e localhost, 127.0.0.1 is also supported)
#####**username**
This is a simple true:false
#####**password**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.
#####**host**
The port in which the RPC will be running. It is important to notice, that we currently only support ssh_port on 22. Although this could be easily edited.
#####**path**
Full path for the Veil-Evasion.py file.
#####**ssh**
This is a simple true:false
#####**ssh_user**
The username VeilEvasion will be using to connect. If ssh is false this value is not required.

### slack
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```json
"slack" : {
  "webhook" : "https://hooks.slack.com/services/XXXXX/YYYYY/ZZZZZZ",
  "username" : "Cartero",
  "channel" : "#general",
  "adminweb" : "http://localhost:9090"
  }
```
#### Variables
#####**webhook**
This variable should be the RPC & SSH IP/hostname in which VeilEvasion will be running. (i.e localhost, 127.0.0.1 is also supported)
#####**username**
The port in which the RPC will be running. It is important to notice, that we currently only support ssh_port on 22. Although this could be easily edited.
#####**channel**
Full path for the Veil-Evasion.py file.
#####**adminweb**
This is a simple true:false
