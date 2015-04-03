### Building Commands
Commands have a fairly simple and straighforward design. Each commands needs to be stored either in **_Cartero/lib/cartero/commands/*.rb_** and **_~/.cartero/commands/*.rb_**; in order to be picked up by the Framework. 

Additionally, they need inheret from **::Cartero:Command** and be part of **Cartero::Commands**. The name of the command should also by coding style follow Capitalize system.  **CommandName** should be stored on a **command_name.rb** file. 

```ruby
module Cartero
module Commands
class CommandName < ::Cartero::Command
# Code Here
end
end
end
```
Once you have that there are a few methods that need to be present in order to work. The two most important ones are **initialize()** and **run()**. Optionally, you have **setup()** and **after()** which will be executed before **run()**. On the framework the rule of thumbs is to perform all checks and external loads on setup and run will be responsible for actually executing whatever you want to "run". :)

The **initialize()** method should only contain a **super()** that declares and prepares our command. super takes the following commands. 
1. **Hash{}** that will contain all of the command description, long name.  
2. **Block() do end** that contains the OptionParser obtains your command should have. _Note: The interactive version of Cartero will potentially also make use of this_

##### Full Command Example.

```ruby
module Cartero
module Commands
class CommandName < ::Cartero::Command
	def initialize
		super(
          name: "Long Command Name Here",
          description: "Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
          author: ["Author Name <noname [©] cartero.com>"],
          type:"General",
          license: "LGPL",
          references: [
            "https://section9labs.github.io/Cartero",
            "https://section9labs.github.io/Cartero"
            ]

    ) do |opts|
      #OptionsParser options available here.
			opts.on("-x", "--xoption [DATA_FILE]", String,
    		"Description of command option") do |data|
      	@options.xoption = data
    	end
      opts.on("-y", "--yoption [DATA_FILE]", String,
        "Description of command option") do |data|
        @options.xoption = data
      end
      # help() option already provided.
      # --list-options for auto-complete automatic.
    end
  end

  def setup
    # This will be hooked and run before run().
    # It is meant as a method so the commands can run everything before that.
  end

  def run
    # Everything that will run.
  end

  def after
    # This is the place to run clean-up code.
  end
end
end
end
```

* [Commands](Commands)
 * [AdminConsole](AdminConsole)
 * [AdminWeb](AdminWeb)
 * [BeefConsole](BeefConsole)
 * [Cloner](Cloner)
 * [GoogleVoice](GoogleVoice)
 * [IMessage](IMessage)
 * [LinkedIn](LinkedIn)
 * [Listener](Listener)
 * [Mailer](Mailer)
 * [Mongo](Mongo)
 * [Servers](Servers)
 * [Templates](Templates)
 * [Twilio](Twilio)
 * [Update](Update)
 * [WebMailer](WebMailer)
 * [Xmpp](Xmpp)
*