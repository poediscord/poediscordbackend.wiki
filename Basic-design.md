## backend api laid out uri style:

right now i have these mapped pretty directly to our old style of doing things plus ideas from the python discords bot
we might want to switch stuff like `warn` over to seperate `filter_violation` things

```
audit/			# log of actions in the server, would also be posted to hidden channels by the bot
	channel
		create
		delete
		update
	guild
		update
	member
		ban
		join	# bot side this would need to reapply roles
		remove
		unban
		update
	message
		delete
		edit
	role
		create
		delete
		update
	
mod/			# log of actions taken manually by mods. search features for this are important
	member
		log	# full list of actions taken on a user
	ban		# also make sure people cant ban above their paygrade
		apply
		remove
	infract		# basically a behavior based 3 strikes your out system, also sets roles on the user to show everyone they are naughty
		apply
		edit
		remove
	mute		# system needs to be able to reapply this if the user leaves and comes back
		apply
		remove
	note		# eg 'user x was freaking out over something dumb in crafting-advice, stopped when asked'
		add
		edit
		remove
	role		# logging roles like exile/tooldev/unhelpful, also so the bot can give them back if the user leaves
		add
		remove
	warn		# automatic points given to people based on filters. too many and ur gone
		add	# might send user a message and gives them 'points'. points are bad
		remove	# removes points
		
		
options/		# lets the web interface be used to control the settings
	filter/		# update filters and how many points you get from violating each set. regex mostly but maybe also spam settings
	channels	# map the bots need for named channels->actual channels
	roles		# map the bots use of roles to actual roles on the server, possibly determine who controls who
			# also prob mark roles as 'get back when they rejoin' unhelpful and mute should for example always return
	warnings	# options for warning, eg kick at 100, ban at 200.

	commands	# custom info commands like !leagues, dont need to log their usage for the most part
	
	pob		# settings for the pob stuff, like which channels it should be in +which mode?
```

## bot side api
```
member/
	dm
	ban		# add/remove/status
	mute		# add/remove/status might end up just being role but there is also a 'server mute' that we might have to toggle for voice
	role		# add/remove/list
	
message/
	send
	update
	remove
	# maybe a special pagination api
	
options/
		# all that same options stuff basically
```
## commands

things people can do with the bot
prob have a standard input format for most things like
`useritappliesto duration reason`
user should be able to be a mention or a userid
duration should be something like `7d` `1y3m` `6h` etc

i am also thinking that by default stuff like note should default to add but we might have to be careful with parsing to avoid little jonny tables with a cute name messing it up

!ban  
* if the user is already banned, ideally update their duration [and add another log entry for historical reasons]  

!unban

!mute
* same as ban, if they get muted again update the duration

!unmute  

!infract  
* [low priority]
* right now we have a 3 strikes your out system, so this should increment their counter and apply infraction roles to the user.
* also an infraction removes exile so maybe we integrate that

!note [update noteid] [remove noteid]
* update, remove

!role [remove] user role

!warn user points reason
* let us give negative points to clear warnings? 
* or maybe let them pardon specific warnings and thus points for them idk sounds tedius
	
!log userid
* prob steal the cool pagination code from pydiscord to let you browse a users rapsheet, otherwise just stats in discord and the full details on the site.
	
## warnings

warnings are a point system we use right now. when you do bad stuff and the bot notices it gives you points.
right now 100 points = kick, 200 = ban.
dropping the n word is 101 points. that means twice is auto ban if you came back.
other things are fewer points. like twitch emotes used to be 1 point.
`c***` and other rude phrases of that level like `f*** you` and `kys` i think are 10.

## filters

seems like regex filters can live on the bot, and just just reports when someone breaks it.
then the backend decides what to do with them and their new warning point total.
things that violate these are always deleted, so having the bot do that without waiting for the response from
the back end seems reasonable

non regex filters are more complex.
theyll be stuff like discord invites, same message posted a ton of times, mass pings etc
presumably this part can live mostly on the bot too and just report to the back end when it notices it happening.
most of this stuff results in warning points

we also dont want to pm for stuff we think is being done by a bot, just stuff real people do, so they stop.
