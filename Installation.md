## Automated Installation
If you are lazy, and just want things to work. Well you might want to go into the Manual Installation write-up or you might want to blindly trust a curl download that pipes itself to bash and executes things on your machine.

Using brew 2.1.5 ruby as default ruby library
```shell
❯❯❯ curl -L https://raw.githubusercontent.com/Section9Labs/Cartero/master/data/scripts/setup.sh | bash
```
Using RVM 2.1.5 ruby installation
```shell
❯❯❯ curl -L https://raw.githubusercontent.com/Section9Labs/Cartero/master/data/scripts/setup.sh | bash -s -- -r
```

## Manual Installation

#### Dependencies
##### Ruby
```shell
❯❯❯ \curl -sSL https://get.rvm.io | bash -s stable --ruby
```

##### MongoDB
Cartero makes use of MongoDB to store data on the Listener and Admin side of things. Because of the version of MongoMapper being used, MongoDB 3.0 is recommended/required.
On OSX:
```shell
❯❯❯ brew install mongodb
```

On Ubuntu / Kali / Debian
```shell
❯❯❯ apt-get install mongodb
```

On Arch Linux
```
❯❯❯ pacman -Syu mongodb
```

#### Cartero Framework
Once we have all external system dependencies satisfied; it is time to install the actual Framework. In order to do that, we first need to clone the repository

```shell
❯❯❯ git clone https://github.com/section9labs/Cartero
```

Next, we will open the Directory
```shell
❯❯❯ cd Cartero
```
The last step is to install bundle (if not already installed) and install all cartero's ruby gem dependencies. This can be done very easily by running the following commands.
```shell
❯❯❯ gem install bundle
❯❯❯ bundle install
```

We now have a working Cartero environment. Lets execute the tool for the very first time.

```shell
❯❯❯ cd bin
❯❯❯ cartero
```
or
```shell
❯❯❯ bin/cartero
```

_Note: if you want to have Bash AutomComplete support you want might add Cartero/bin to your path and source Cartero/data/scripts/CarteroComplete.sh. Last, but not least, commands such as VeilEvasion, MSFVenom or Beef do require tools available either on this machine or an eternal server VM in order to run. For more information refer to [External Tools Setup.md](External Tools Setup.md)_
