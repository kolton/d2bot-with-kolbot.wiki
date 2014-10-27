# Step 1.
Update manager to latest version:
[Official link](https://www.assembla.com/spaces/d2bs/documents/dLp8yE4FWr47Jcdmr6bg7m/download/dLp8yE4FWr47Jcdmr6bg7m)

# Step 2.
Add irc profile. (red frame)

![](http://i.imgur.com/fYNiFQu.png)

1. profile name

2. server adres and port

3. irc username (dont need to be real: ~**bot**@battle.net)

4. leave empty or write whatever you want

5. nickname on irc

6. channel to join

7. our secret password

8. our secret prefix

*msg channel

if enabled bot write all msg to channel set on field 6.

if disabled bot write via pm

# Step 3.
Start your **IRC** profile

# Step 4.
"login" to your irc bot. 
write pm to ircbot.

`Msg Prefix(8) + identify + space + Confirmation(7)`

it this case:

`.identify password`

you should get msg from ircbot:

` from console     - You have been Identified`

now you can use all commands.

# Commands List
`.identify "password"` login

`.stop profilename` stop profile

`.stop all` stop all profiles (**including IRC profile**)

`.start profilename/all` start one profile / all profiles

`.mule profilename/all` send mule request for profile / all profiles (don't work :|)

`.status profilename/all` list current profile status/list all running profiles

`.list` list all profiles (running and stopped)
