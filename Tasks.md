# Task based workflows
A potential task focused workflow.

As you know, discord is not a reliable message passing system. Thus our procedures should be built with that in mind.

Some (most?) task types should implicitly map their status to an entry in the activity log. Tasks will have stages, which should be persistent so if something goes wrong we can try to pick up where they left off. I presume for Activity Log Tasks that the state will be mapped to that entry as part of those Task objects api.

## tasks:
Seems the core of the system is a db, mq and task system.
The tasks/mq should be persistent and tasks could in theory be most of what the back end does.
Grab items in the queue, either return a query from the db or set off a task.

Right now i presume the tasks persistence is in the regular db. On boot/bot connect if we find that have unfinished tasks we need to resume them from where ever they left off. If our mq library also has a nice task system perhaps we would rethink this.

Tasks would likely need to have explicit stages in some way, and something indicating when to move to the next one. Similarly they should have a system to persist what stage they completed. 

How to handle scheduled future commands and commands in the queue when we know the state will cause them to fail?
For example when a user joins we would schedule them to receive the Member role later. If they leave we can cancel that. What if the task to give them that occurs while they are being *banned*? Do we let the task error out or do we have a lock on the member so one has to complete before the other starts?

## Potential ban workflow
Here our resource is the target user. If the reply message is lost its not a big deal, log and try to continue.

Key:
```
From🠶To  
🄑 Bot  
🄒 Backend/db controller
🄓 Discord  
🄣 Task
```


* 🄓🠶🄑🠶🄒 mod does !ban
	* 🄒🠶🄣? Create Task: Ban with params (initiator, target, duration, reason, [msgid])
		1. 🄣 Initialize Task
			1. 🄒 Make sure initiator is allowed to use command
			1. 🄒 Make sure initiator is allowed to ban the target
				* if not we cancel this and fill out a reply that says we refuse.
			1. 🄑🠶🄓 Create reply to store status, "Banning x until y", save in msgid
		1. 🄣 Send Ban DM
			1. 🄑🠶🄓 Bot attempts to DM the user its ban message
				* if this fails, move on with our lives and maybe log that we couldnt send the dm
			1. 🄑🠶🄓 Update reply to indicate that user was dmd or not
		1. 🄣 Ban User
			1. 🄑🠶🄓 Bot attempts to ban user
				* if it fails because user already banned, mark reply as already complete and go to finalize task
				* if it fails because the user left, switch to scheduling a hackban [how to do that TBD]
			1. 🄑🠶🄓 Update reply to indicate that ban has been submitted
		1. 🄣 Associate Events
			1. 🄓🠶🄑🠶🄒 Bot receives Ban Event naturally and sends them to backend
			1. 🄒 Associate those events with our activity log entry as we notice them, finished when banned event
				* its possible that these events come in before we get here, need to be able to look back at events that were incidental.
		1. 🄣 Finalize Task
			1. 🄒 Schedule unban as a future task associated with this Activity Log entry if needed
				* update an existing scheduled task if one exists based on the new duration
			1. 🄒 Create entry in Rapsheet log if this task banned the user or updated their duration
			1. 🄒 Mark user as banned
			1. 🄑🠶🄓 Update reply to indicate that the ban is complete.

If the unban task fails, we need to log that and reschedule it for later.

* 🄒 Backend notices a users ban expired.
	* 🄒🠶🄣 Create Task: unban with params (target, undoes=ban_activitylogid)
		1. 🄣 Initialize Task
			1. ?
		1. 🄣 Unban user
			1. 🄑🠶🄓 Bot attempts to unban user
				* if it fails because user is unbanned, guess we are done here.
				* if it fails for other reasons notify someone i guess and reschedule, marking entry in Activity Log as failed
		1. 🄣 Associate Events
			1. 🄓🠶🄑🠶🄒 Bot receives Unban events naturally and sends them to backend
			1. 🄒 Associate this event with our activity log entry as we notice them, finished when we see it
		1. 🄣 Finalize Task
			1. 🄒 Create entry in Rapsheet log if this task unbanned the user
			1. 🄒 Mark user as banned in db
			1. 🄒 Update the initating ban's Activity Log entry status to pardoned i guess
			1. 🄒 Mark the scheduling thing as done so it doesnt try again
			
Also we will want to try to notice if a mod bans/unbans someone. Periodically checking the audit log and ignoring our bots entries should do that. We could then cancel any scheduled unbans that were created prior, alternativly we could let the scheduled unbans fail to ensure we never risk forgetting to unban someone. Its possible someone gets manually unbanned, !banned, then the bot checks the audit log and sees the unban. We wouldnt want to cancel a scheduled ban in that case.

### API's needed for Ban workflow
Backend system commands:
* members/id/
  * ban
  * unban
    * can be scheduled for later.

Backend Events, submitted by the bot generally
* guild/id/
  * member_joined
  * member_left
  * member_banned
  * member_unbanned

Backend models:
* activity_logs/ [create, update, delete, query]
* roles/id/
  * discordid
  * permissions
  * rank - some sort of indicator who can ban who

Bot commands:
* members/id/
  * ban
  * unban
  * dm
  * role [add/remove]
* messages/id/ [create, update, delete]

Bot models:
* channels/id/ [query]
* guilds/id/ [query]
* members/id/ [query: roles, name, etc?]
* roles/id/ [query]

Example unban task
===
A potential task example. That tasks can be continued later does complicate how we code them.
```python
# here i assume we do some meta programming to let the task system automatically
# store the tasks member data and stage and similarly restore them if we restart
# a task. we should assume in the tasks that stages could end up being run
# multiple times
# for now i have self.manager as our link to the right internal api set, but 
# there are other ways to do that.
# this should largely hide the way the backend db/mq actually behaves.

@permissions.required_tag("ban_users")
@api.register_command("member", "{target}", "unban")
class Unban(Task):

    # list of params in the __init__ call and which ones persist between stages
    # can also act as the list of parameters for the api
    
    #initiator: TaskInitiator this one is prob part of the base Task class, 
        # and needed for permissions
    target: User
    reason: Optional[string]
    pardons: Optional[RapsheetEntry]
        
    async def begin(self):
        if isinstance(self.initiator, InitiatingUser) or 
            isinstance(self.initiator, ScheduledTask):
            if not self.message:
                self.message = await self.manager.bot.channel_reply(
                    self.initiator, 
                    f"Unbanning user {self.target.mention}")
            return self.unban_user
            
        elif isinstance(self.initiator, UnclaimedDiscordEvent):
            # eg a mod right-clicked someone and we noticed it go unclaimed in 
            # the audit log since that means they are already unbanned we can
            # skip making the bot do that
            return self.events
        elif isinstance(self.initiator, Resync):
            # if we requested the list of banned users and it didn't match our
            # stored state.
            # eg while we were down mods right clicked some peeps. 
            # These wont have an event
            return self.finalize

        else:
            raise RuntimeError("Invalid initiator")
            
    async def unban_user(self):
        try:
            await self.manager.bot.unban(target)
            
        except BotApi.UserNotBanned e:
            if self.message:
                await self.manager.bot.update_message(self.message, 
                    f"Can't unban {self.target.mention} because they were not banned!")
            raise Task.TaskFailed(e)
            
        except BotApi.Exception e:
            if self.message:
                await self.manager.bot.update_message(self.message, 
                    f"Can't unban {self.target.mention} because of error: {e}")
            raise Task.TaskFailed(e)
            
        return self.events
        
    async def events(self):
        # presumably some sort of timeout on this / how far back in time to look
        # at past events
        # for example if this task restarts after a crash it might miss the
        # event and need to get the info from the audit log/refreshing the ban
        # list. We likely will have a db table with unclaimed events that
        # removes them after some period of time.
        # this particular event will be some combination of the normal
        # MEMBER_BANNED event and scanning the audit log
        try:
            await self.manager.bot.claim_event(BotApi.MEMBER_BANNED, self.target)
            
        except BotApi.EventNotFound e:
            if self.message:
                await self.manager.bot.update_message(self.message, 
                    f"Did not see {self.target.mention}'s ban event.")
            raise Task.TaskFailed(e)
        
        return self.finalize
        
    async def finalize(self):
        # assume we have a fancy pythonic api for the db
        user = self.manager.users[self.target]
        
        # taskid so that we dont accidentally add the same entry multiple times
        user.rapsheet.append( 
            self.taskid, "Unbanned", self.reason, self.initiator )
        
        if self.pardons:
            user.rapsheet[ self.pardons ].status = Rapsheet.Pardoned
        # do we set a status flag, or do user.status reads query the rapsheet
        # and get the last 'banned' or 'muted' entry?
        #user.status = User.Status.Normal
        
        return Task.TaskComplete
```