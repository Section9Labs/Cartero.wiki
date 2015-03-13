#Welcome to the Cartero wiki!
![](https://camo.githubusercontent.com/5eac524794d4792fe0c11eec4989cd4ad156f319/687474703a2f2f69636f6e732e69636f6e617263686976652e636f6d2f69636f6e732f73696d696f67726170686963732f6d697865642f3132382f4d61696c426f782d69636f6e2e706e67)

### Description
A Phishing Framework with a CLI tool as its main interface. The project was born out of necessity on projects. Even though there are many projects out there, we were not able to find a suitable solution that gave us both easy of use and customizability.

Cartero is a modular project divided into commands that perform independent tasks (i.e. Mailer, Cloner, Listener, AdminConsole, etc...). In addition each sub-command has options.

For example, if we wanted to clone gmail.com, we simply have to perform the following commands.

```shell
❯❯❯ ./cartero Cloner --url https://gmail.com --path /tmp --webserver gmail_com
❯❯❯ ./cartero Listener --webserver /tmp/gmail_com -p 80
Launching mongodb
Puma starting in single mode...
* Version 2.8.2 (ruby 2.1.1-p76), codename: Sir Edmund Percival Hillary
* Min threads: 4, max threads: 16
* Environment: production
* Listening on tcp://0.0.0.0:80
Use Ctrl-C to stop
```

Once we have a site up and running we can simply use the Mailer command to send templated emails to our testing victims:

```shell
❯❯❯ ./cartero Mailer --data victims.json --server gmail2 --subject "Internal Memo" --htmlbody email_html.html --attachment payload.pdf --from "John Doe <jdoe@company.com>"
Sending victim1@company.com
Sending victim2@company.com
Sending victim3@company.com

```
