**To create a plugin for the bot copy the below template**
import discord
class default:
	def setup(minibot):
		minibot.addCommand("hello", default.helloworld, "Help Description For This Command")
		minibot.addCommandNoPrefix("hello2", default.helloworld2, "don't use the prefix when saying this command")
	async def helloworld(minibot, message):
		await minibot.client.send_message(message.channel, "Hello world")
	async def helloworldtwo(minibot, message):
		await minibot.client.send_message(message.channel, "Hello world 2")
**Put your code to run when the plugin is activated in setup

minibot.addCommand(command, callback, help) adds a command
The command is the thing that you will need to say to run the command. 
The callback is the function to run.
The help is the help message when people run the command help

minibot.addCommandNoPrefix(command, callback, help)
works exactly the same as minibot.addCommand but the command will not need to be run with the botwide prefix

It is worth noting that your file name should be pluginName.py and your class name should be pluginName. Any other names will result in an error
**
