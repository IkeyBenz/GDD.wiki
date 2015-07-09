Welcome to the GDD thing!

#OBJECTIVE#
You are a soldier flying in a helicopter. In your view you see two other helicopters being highjacked. Your goal is to kill the high-jackers on each helicopter before they kill any passengers.

#MECHANICS#
Your score increments based on how much time you are around before you die. 		As time goes, the high-jackers’ health gets greater and greater. To shoot at a		high-jacker, simply tap on them. Trick is, that the helicopters they’re in are 			constantly moving, and you might miss them. If you hit a passenger by mistake, 		GameOver. When your score gets to a certain point, high-jackers get a little 		smarter. If you shoot at them but miss, and also miss the passenger, you’ll have 		two seconds to try again before he shoots the passenger. The helicopters will also get farther away, making the targets smaller. Eventually the high-jackers will shoot back at you.

###(FUTURE) POSSIBILITIES###
High-jackers with armor on them: the later waves could require you to hit them in a certain place on their body in order to kill them. Coins could fall out of high-jackers after you kill them. Collect these coins to upgrade your weapon. A reload function where the player has a limited amount of bullets, so they can’t just spray fire.

#LEVEL DESIGN
Ideally, it will be one level with multiple waves of high-jackers. The level should look something like: The edges of your screen will look like the inside of your helicopter. In the center of that, there will be two helicopters slightly moving in front of you. Those helicopters will have a side facing you that is completely opened, exposing the high-jackers and the passengers. Each level will look like this but after every wave, the number of helicopters might increase as well as the number of high-jackers in them. After you kill the high-jackers, their helicopters will fly out of your field of view and you’ll get a popup saying “Wave \(waveNumber) Completed!” Then five seconds later more helicopters will fly into your view at higher difficulty. 

#TECHNICAL#
###Controls:###
Tap on high-jacker to shoot at him.
###Scenes:###
Two scenes: Initial startup screen, has the play button. Game scene, playing it.
###Classes/CCBs:###
Helicopter class and CCB
High-jacker and Passenger CCB (maybe also classes I’m not sure)
Gameplay class and CCB
Startup Screen CCB (maybe also class)


#Schedule#
###WEEK 4
- Monday:
        Acquire all Media + Art content
Tuesday - Wednesday:
        Finish up Acquiring art content, set them up in Sprite Builder. Start working on 		animations.			
Thursday - Friday:
	Finish animations + setup code connections. Map out a plan to program the 		game in Xcode(what classes to make…), ask an instructor if its setup well, edit 		based on feedback

###WEEK 5
  Monday - Thursday:
	Program the game, get constant feedback and help from instructors on setup.
   Friday:
	Have the main functionality down, doesn’t need to be pretty. Have other students 		playlets and get feedback.
	