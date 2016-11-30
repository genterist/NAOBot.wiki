Welcome to the NAOBot wiki!

# 1. Abstract
Basically a brief walk-through of the whole thing, why we do this, what we want to get out of this, what we want the audience to take home

# 2. Introduction

## 2.1 Initial assignment
The purpose of this project was initially broken down into four distinct parts. First, become knowledgeable on the NAO's software systems and hardware by studying both Aldebaran Robotic's documentation about the NAO, and also by searching for outside material that has been created by the NAO development community. Second, develop a more robust collection of movements and performance actions for the NAO so that it can perform a more interesting range of movements than it's pre-set actions allow.

Third, augment the NAO's speech capabilities so that it can carry out conversations with those around it in a meaningful way. Fourth, document our experiences with developing with the NAO extensively so that those that pick it's development in future semesters can quickly learn what we have and use it as a jumping off point for future development.

After these development tasks are met, with any remaining time, we intended to dive deeper into the technical aspects of the robot, including facial recognition as well as storing installed software upon the NAO itself to remove the seemingly necessary need for a wireless connection to operate the NAO in demos.

Ultimately, the goal of this project is to learn NAO and to not only prove that development of it's systems is feasible, but to show how it can be done in a very concise manner.

## 2.2 Assignment
The deadline for this project was the 5th of December, ultimately leaving us with approximately 7 weeks to complete all of our tasks, including both research and development. This tight deadline definitely restricted what we could accomplish during that time frame, particularly when it came to the more complex side of the development, which had to be completed in roughly 4 and 1/2 weeks.

# 3. Acknowledgement
A brief thanks to all people who helped along the way.

# 4. Presentation
![Dr. Keith Miller](http://learnserver.net/faculty/keithmiller/wp-content/plugins/widgetkit/cache/gallery/65/miller3-3451610790.png)
Dr. Miller hired us for this project to create demos and develop the NAO so that it is more useful in future demonstrations around the country as well as for his work with children at the St. Louis Science Center.

The project name we decided upon for this project is 'Hello NAO', a combination of our chosen team name 'Hello World' and 'NAO'. The team includes Tam Nguyen (Project Manager), James McCune (Solution architect - Robot Movements), Patrick Baker (Solution Architect - Smart Capabilities), and Nick Burose (Documentation Manager).

![NAO](https://www.ald.softbankrobotics.com/sites/aldebaran/files/styles/638x314/public/nao_who_is_nao_0.png?itok=X25H1nB6)

The our robot - the NAO robot - is currently in it's 5th generation of iteration, and about 9000 units have been sold for use worldwide. At 57 inches in height, the NAO was developed to be an "endearing, interactive, and personalizable companion" according to [Aldebaran Robotic's website](https://www.ald.softbankrobotics.com/en/cool-robots/nao). 

[ [read more](https://github.com/genterist/NAOBot/wiki/4-Presentation) ]

# 5. Management
Team "HelloWord" decided to pursue a modern approach to project management while staying close to the traditional model of using iterations, developing user stories, task-based and test-based developments and so on. In this section, we will describe in details what we had done to employ the new method, what are the successes and challenges in implementing it.

Our team research statistics
[![Research stats](https://i.imgsafe.org/f2f7d1c1f8.png)](https://i.imgsafe.org/f2f7d1c1f8.png)

We use Bitrix24.com for our project management.
![Bitrix24 - features](https://i.imgsafe.org/5dc2edc17d.png)

Our project spans through 4 phases
[![GlobalScgedule](https://i.imgsafe.org/5e5ffa9da0.png)](https://i.imgsafe.org/5e5ffa9da0.png)
<br/>

Our strategies include:
* Flexible cooperation schedules
* Member oriented
* Emphasis on re-usable contents

We did face several hard issues:
* Time management issues
* Human resource issues
* The learning curve issue

[[ READ MORE ](https://github.com/genterist/NAOBot/wiki/5----Management) ]

# 6. Research and development
## 6.1 Equipments needed
The NAO - Most of the project development centered around the NAO robot loaned to us by Dr. Miller. This robot was named "Johnny 5" and was pretty much pivotal to the development process as the simulated robot on Choregraphe left a lot to be desired. 
![Pictured: Johnny 5](http://www.cortexdynamo.com/images/products/robots_and_droids/Aldebaran_Robotics/NAO-Robot/Aldebaran_Robotics_NAO-Robot-08-blue.jpg)

Carrying case - Because the NAO is a very expensive piece of hardware, the carrying case was also extremely helpful for transporting the NAO between destinations(both to our homes and to campus for the in-class demonstration).
![NAO carrying case](https://www.generationrobots.com/img/cms/NAO%20Next%20Gen/ValiseStormiM2720.jpg)

### Other Equipment:
![router](http://pc.net/images/db/netgear_router.png) ![Charger](https://cdn.shopify.com/s/files/1/0951/8260/products/Charger_free3.png?v=1441802917) ![Ethernet Cable](http://www.groundcontrol.com/galileo/images/Ethernet_Cable3.jpg) ![white board](http://3.imimg.com/data3/AX/JL/MY-1373098/white-board-250x250.jpg)
## 6.2 Official Software
<describe softwares needed to effectively program NAO>
## 6.3 Movements
Aldebaran provides several ways for movements to be made, including c++, python, and a feature in Choregraphe called Timeline. Timeline is a good place to start, as it provides everything graphically. More advanced features and processing can be implemented in code.

One of the main goals of this project was to extend a library of pre-built moves. This was accomplished, mostly, by integrating 2 other libraries provided by [F.U.N. Lab](http://funlab.nd.edu/) and [Boyault Matthieu](http://hackerspace.cs.rutgers.edu/library/NAO/boyault.matthieu.free.fr/index.html) with moves from a current library. F.U.N. Lab has excellent documentation and information about there team at the link.

For more information about our documentations on robot's movements, please visit [https://github.com/genterist/NAOBot/wiki/6.3-Movements](https://github.com/genterist/NAOBot/wiki/6.3-Movements)

## 6.4 NAO Intelligent Chat
We use Python's Speech recognition module to parse recorded human's voice into text. We send the text to a chat bot web service. Answer string from the chat bot will be received and deliver to the user via Alderbaran's buit-in text-2-speech engine.Please click the image below to get to a more detailed documentation of this feature.
[![screenshot](https://i.imgsafe.org/ef4a688564.png)](![screenshot](https://i.imgsafe.org/ef4a688564.png))


## 6.5 Other Advanced Capabilities
<describe other advanced programs developed for NAO>
## 6.6 Tools
<finished>

# 7. Conclusion

## 7.1 Statement
Our official conclusion about this project
## 7.2 Advices
Advices for future groups developing on NAO
## 7.3 Future applications
Our visions on how to apply NAO to real life
# 8. References
<list of references>
## 8.1 Website
<links to websites>
## 8.2 Software
<links to downloading softwares>
## 8.3 Code
<links to codes>
## 8.4 Table of Figures

# 9. Appendix
