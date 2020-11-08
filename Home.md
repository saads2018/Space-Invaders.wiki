
Welcome to the Space Invaders Game!!!

# Executive Summary

Space Invaders which was released all the way back in 1978 is not only a classic but also one of the most famous games of all time. It has inspired developers and gamers alike to create games, becoming the inspiration for games such as Atari's Asteroids, and Galaga as they are designed based on space invader’s interface. We chose this game as we think it represents old school gaming and is appealing to audiences of the current generation as well. However we plan to add a modern spin to the game so that it's more suited for the current era but enough so that it does not lose its retro aspect. 

Space Invaders, originally, was built by Tomohiro Nishikado for the Taito 8080 arcade system. It involves the player controlling a spaceship which they are only allowed to move sideways and shoot lasers out of. The goal is basically to destroy all the enemy spaceships using lasers. The player can use obstacles between the enemy spaceships to protect themselves from enemy lasers. The player is given a set of lives and the score of the player increments each time an enemy spaceship is destroyed. 

Through the Disciplined Agile Delivery process or DAD in short, which is mainly made use of as it helps teams to make easy and simple process decisions, we plan to divide our project and accomplish this task. The Disciplined Agile Delivery is divided into three phases. The first is the inception phase where the decision for what kind of features to be added is made and the product owner is consulted to get feedback and finally finalize objectives for the project. The construction phase deals with the construction of the code as in adding features such as a powerup ability. The powerup ability demonstrates one of the ways how our group is modernizing the game as it was not available in the original version of the game. Finally, the transition phase will finalize and release the game.

This report will describe the different aspects of the project such as exploring the risks the project can have, the assumptions that we have to make, It describes the initial architecture the program will follow, the scope of the project as in exactly what additions are to be made to the game, the release plan we intend to follow to maintain a specific timetable and meet deadlines for each part of the development process, and the problem we are trying to solve. It will also explore the roles of each team member and the product owner along with the resources required or needed to complete the program. 

# Problem

Video games and the gaming industry has been a big part of people’s culture for a long time and in recent years it has become even more significant with an overwhelming amount of games being released each year coupled with the rise of esports throughout the past decade. 
As a result of this, video games have matured to become a cultural touchstone extending its relevance way beyond the scope that early games reached.

But with such a large amount of games being developed and published by so many companies over the easier, most people have forgotten about the older generations of games, specifically arcade games and early console games from the 1980s to the ’90s. These games which lay the foundation for games to come are at the risk of being forgotten and last forever. The product which the team plans to develop and promote aims to give a chance for people especially children and teenagers to try out one of these classic games and appreciate the effort that the developers have put into evolving games into the current state it is throughout the years. 

The product that is to be developed is an existing program and currently has some problems/limitations. Although the core gameplay mechanics have no problems, we wanted to give it a modern twist while keeping the essence of the classic arcade game that people loved.
This is done because there is a problem of people, especially the younger generations of gamers being hesitant to try out old games as they feel as if they are inferior or poorly made compared to large-scale, high-performance games nowadays. In order to overcome this, our team plans to include features such as customization options and additional player lives into the game to make it more fun and lively to the player.

After the improvements are implemented and the product owner's approval is validated, the product will be ready to be deployed for the users to play.


# Initial Architecture

## MVC Model

The high level architecture that we picked for this project is the MVC model or better known as the Model-View Controller model. We pick this interface because we realize that we have this game which will have a user interface which can be interacted with by the user. To make sure we implement the user interface the right way with proper attributes and with proper functionalities we have to make sure we are really involved with the project, so that is why we pick the Model-View Controller model. In this model there are 3 main elements that have been connected in order to separate and divide the base program logic into  equal sections. Each element deals with a specific aspect, this helps us scale up the project and really extend it, which in this case is our main task. Team members will be able to work independently without interfering with others work, this will help maintain the sanctity of the program. Independence will allow them to focus on their program and not be too involved in each other's work. The 3 components are model, view and the controller.

To get into the specifics of the game and how it relates to the three components, we know that the model is the classes that we are making in the program. The classes will hold the operations and they will include how the game works, what will it do and where the code will be implemented. The view part of the architecture obviously relates to the user interface. This is the part that is seen by the user, this part is not something we have to work from nothing, some part of the UI has already been created we just have to improve and extend it. The decisions and extensions will help make the UI more accessible, effective and flexible. Lastly, we have the controller component which basically is going to be dependent on the user meaning the controller is the inputs by the user. So, in this case the left, right and space will be the inputs, the outcome of these commands will depend on us, the outcome will be what we implement.
 
## Initial Workbench

In this case we chose a GitHub repository of a game with a pre-built GUI, which we now have to alter and extend with proposed features. We will have to fix any errors the program  presents and then carefully put in our extensions around it. All in all, we will have to put work in to match our scope and goals.

## Modelling Solutions

This is a project that has coding in it, we have to program using C# so in order to represent all the classes that will be made, all the fields that will be made and all the methods that will be made. The perfect modelling solution is the UML diagram as it will represent all the functions and fields and it will also do a really good job in representing the relationships between the classes. This UML diagram is one that all the members are familiar with and will be able to make easily. Further on in the project other models may also play a big part but for now the UML diagram is the option we have chosen.

## Modelling Strategies

Meeting sessions will have three members in it. There are going to be discussions made, points heard and solutions resulted. We are not going to make the meeting formal with a ton of principles and regulations. The meeting will be held in a safe space with friendly, open and frank conversations. This will help increase the level of communication in a meeting with everyone feeling confident about what they are saying.

# Scope/Initial Requirments

There are a number of features that are to be added on to the existing game. These will be implemented aside from the already existing gameplayer features of the original game. The scope of the project isn’t too large with about 8 features needed to be implemented into the game. 

There are 3 major stakeholders involved in the project :

* Project Owner:- Provides needed funding to the project development and provides feedback on the features being implemented.

* Product Development Team(3 members):- In charge of implementing all the features proposed into the game and taking feedback from product owners to improve the product.

* User/Player:- People who play the game and provide feedback on the game. 

List of features that were proposed to be developed and added to the game:-

* New and improved start menu
* Customization of the player ship (colors/ship type)
* Additional lives for player
* Bonus effects for the player if he/she survives a certain amount of time
* Increased difficulty level options
* Improved UI
* New sound effects
* Display high score of the player

**Use Case Diagram:**

![SWE20001_DT_7_Use_Case](https://user-images.githubusercontent.com/55313654/98459499-57853e00-21d6-11eb-87be-7c0bdf2235f2.png)

# Release Plan

The image below displays the release plan set up for the program, the complete development is done over 4 weeks and is separated into phases.

![SWE20001_DT_7_Gantt_Chart](https://user-images.githubusercontent.com/55313654/98459549-de3a1b00-21d6-11eb-9b0f-2a422f6f50c7.PNG)

# Risks

The table with risks, presented below have been analyzed using the DAD methods. The risks have been carefully analyzed and then stated.

### Risk #1

The project might not be submitted before the deadline.

**Mitigation strategy / Contingency plan**

We have to make sure that we do not procrastinate and set personal deadlines for each part of the project. With proper scheduling there should be no problem meeting the deadline.

**Probability**: 65%

**Impact**: 10

**Magnitude**: 9

### Risk #2

Problem understanding and implementing the code.

**Mitigation strategy / Contingency plan**

To avoid problems with the code the team has to work together and gain enough understanding of the solution at hand. Online resources such a stack overflow can help soften the ordeal.

**Probability**: 75%

**Impact**: 9

**Magnitude**: 5
 
### Risk #3

Problem with the devices (laptops/PCs) which members work on. The device may malfunction, get infested with a virus or stop working all together.
 
**Mitigation strategy / Contingency plan**

We have to make sure that the Laptops, have up to date Anti-Viruses installed. We must make sure that the Laptops are in great condition, we must take it to repair shops if we witness any slight problems with it. Finally, we have to let the group know what the current situation of the devices is.

**Probability**: 45%

**Impact**: 7

**Magnitude**: 4
 
### Risk #4:

Conflicts might occur among team members about certain decisions made while implementing the code or just regarding the project overall.
 
**Mitigation strategy / Contingency plan**

To avoid conflicts we have to make sure we communicate properly and set up meetings in which we can hear everyone’s opinion and hear out their approach. The team need to be constructive and mature, they should not act destructive and immature.
 
**Probability**: 25%

**Impact**: 3

**Magnitude**: 5.5
 
### Risk #5:

Understandability issues might occur when another person outside the group, like the project owner or peers try to understand the program and the overall project.

**Mitigation strategy / Contingency plan**

We have to make sure that we explain every part of the code and every part of our decisions and every single part of the project. The documents that cover the fundamentals of the project needs to be extremely detailed and thorough.

**Probability**: 55%

**Impact**: 5.5

**Magnitude**: 4

### Risk #6:

Problems and misconceptions can occur because of unclear communication and commands. These problems can affect the code, the documentation and essentially how this project turns out. 

**Mitigation strategy / Contingency plan**

To prevent this problem we will have to document the plan and the commands given. The communication should be crystal clear and the team members should be more vocal if they do not understand a concept. The members should be friendly and open to communication.
 
**Probability**: 30%

**Impact**: 6

**Magnitude**: 3.75

# Assumptions

a. The project's team members will not change through the entirety of this project.

b. This project coding will be done via the C# programming language.

c. The C# implementation will be done through Microsoft Visual Studio.

d. A GitHub repository will be created, on which group members will share work until the end period.

e. The goal and scope of this project will not hinder or change through the entirety of the project.

f. The proposed additions to the project may be altered, increased or reduced.

g. This project will remain a DAD project and will follow its exact methodology and process. 

# Software Development Process

The Disciplined Agile Delivery Lifecycle is the chosen process which we will use to develop our project in the most effective and efficient way possible. This lifecycle in general is used by developers to describe how a project will progress throughout the development of the project as in what steps will it take, what phases will it go through, and generally give a bigger picture of the whole process. It follows three main phases which consist of the inception phase, the construction phase, and finally the transition phase. 

The beginning phase, also called the inception phase mainly concerns the planning part of the life cycle. It involves setting the objectives, the way through which the process will be achieved, what problems the project could face. The product owner provides us with recommended additions that can be added to the project. It is in the inception phase where the vision of the project is set thus creating documents such as the vision document, and the vision board. They cover the scope of the project, risks, assumptions, architecture, release plan etc. Our objective is a space invaders replica that will be enhanced with various improvements in order to make the game more interactive and fun to play. This phase sets a clear direction for the group setting a clear path for developers of the project. 

The bulk part of the life cycle is the construction phase where the project actually gets developed. It is in this phase where the projects starts to take shape as we will start implementing the different additional features such as creating a main menu, adding difficulty levels, and providing the player with different options for choosing different types of spaceships. The product owner will also be kept in contact to make sure that the project is headed in the right direction. Finally, the project will also be rigorously tested over and over again for error prevention.
The last part of the DAD lifecycle is the transition phase which is basically explained by the title itself as it means that the project transitions from a work-in-progress project to one that is able to be used by users. For our project, we will check for errors, issues, interface, and finally make sure that the user can interact with the game effectively and smoothly. 

![dvp](https://user-images.githubusercontent.com/71264405/98459816-5275be00-21d9-11eb-9393-999a53e1aead.jpg)

# Other Project Details

## 1. Team Makeup (Resourcing Plan)

In order for our project to work effectively and function smoothly, there needs to be a team that is assigned the roles with deadlines and work together to ensure success. Our team consists of three members with Saad Sultan being the team leader, while Nirodha and Saud Sultan are part of the development team. The other crucial member of the project is the product owner who decides what the project needs or what additional features need to be implemented in our Space Invaders game.

The product owner is responsible for setting and finalizing the requirements of the game that the team needs to implement. They are also responsible for providing the team with adequate feedback during the construction phase so that they do not go off track. The team leader has the job of making sure the project is being carried out properly and the developers are following the release plan so that all steps in development lifecycle progress without any hindrances. Additionally, Saad will keep in contact with the product thus maintaining regular communication between the team and the owner. Saud and Nirodha will take part in adding features and coding the program to make it functional with the team leader. Resources that this project will rely on are mostly free online ones such as stack overflow or w3w schools for issues or information, visual studio for writing and editing code, GitHub for sharing code with each other, and finally slack for informative and conclusive group meetings.

## 2. Communication Plans

Through online resources, we should be able to communicate in various ways with each other. The most commonly used method by our group even in recent assignments is the through slack. This website allows us to communicate through a chat system, as well as post images and other types of media in order to share our work. We will utilize daily scrum meetings in order to maintain constant communication and make sure everyone is up to speed with the tasks at hand and the development process. Thus slack will be crucial for our communication agenda. 

However in order for face-to-face communication to occur in this project, we plan to use the services of Microsoft Teams so communication can occur in the most effective way possible. The service will allow us to not only stream live face-to-face meetings with each other and the product owner but also record the meeting to be viewed later by the group members. The group can conduct quick sessions to ensure none of the tasks are misunderstood and assigned properly. 

Lastly, the use of GitHub is going to be very important to the group’s project. This platform will allow us to both share and edit the same codes. Without GitHub, there will be no shared repository for all the members to access and edit, also the product will not be able to examine the progress of the Space Invaders game. Thus, this is perhaps the most important communication process as the other two have many alternatives.  

## 3. Escalation Procedures

These procedures are created to ensure that problems, arguments, or discussions do not escalate and end up affecting the project and its members in a negative way. One of the ways that the group members can resolve any serious issues is through an open discussion between the all members so that the issue can be acknowledged and discussed properly and calmly without much delay. The other procedure can be to contact the product owner for feedback or advice regarding the certain issue so that there is a governing figure to de-escalate situations. Any member who does not complete the tasks assigned before their deadlines shall be given strikes and eventually removed from the team if their behavior remains the same. These types of procedures will make sure the group stays intact and accomplishes the project on time and to its fullest extent.


