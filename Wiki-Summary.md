# Lost-At-Sea
Welcome to Lost At Sea Wiki Summary! This is a summary of the DECO3500 Wiki and does not contain all the information that has been produced by the team. Please use this as a condensed version of the Wiki pages (in less than 1000 words) and hopefully not the assessed Wiki page. For more information and a guideline to follow the design process see [Home Page](https://github.com/DECO3500-2022/Lost-At-Sea/wiki).

# ![Poster](https://user-images.githubusercontent.com/71433203/196400895-f07a6971-b32e-4932-946b-079a7d6a4302.png)

## Links to External Material
### Promotional Material
Please follow the [link](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/Promotional-Material). 

### Prototype
Please follow the links below: 

[Final Prototype URL](http://128.199.80.224:3000/)

[Final Prototype Source Code](https://github.com/DECO3500-2022/Lost-At-Sea/tree/main/prototype/high-fedility)

### Installation Process:
The link below contains a comprehensive guide of installing Ruby on Rails on different OS

https://gorails.com/setup/

However there is one thing to keep in mind, this project runs on Ruby v3.1.1 and Rails v7.0.2.4. The version of Ruby and Rails in the link above may be different

Install the specific versions via: rbenv install 3.1.1 gem install rails -v 7.0.2.4

The database runs on sqlite3 with seeded data (this is included in the project)

### Instructions (if needed):
1. Click the register button (top right) and insert details. The details can be made up but a @ is needed for the email. 
2. See the home page and helpful tutorial.
3. Click the course page button (top right) and enrol in a course.
4. Click the name of the enrolled course to see the course content page.
5. To complete exercises, click a highlighted topic.
6. You will automatically join a voice channel, this can be turned off by clicking the microphone button.
7. Complete the exercise with the online compiler, feel free to ask or answer any comments at the bottom of the exercise page.
8. If a comment is helpful, either reply or reward the person who commented.
9. To see if you have received any medals or trophies, click the account page button (top right) and check the awards tab.

### Link to Instruction Video:
[Video Link](https://user-images.githubusercontent.com/70872692/197107362-4116f8f3-0fd4-4e0e-a3fb-28c3b36475ff.mp4)

## Wiki Summaries
Please follow the header links for more information. 
### [Concept Proposal Summary](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/1.-Concept-Proposal-Summary)
The concept proposal will focus on the domain of online learning (more specifically, coding/programming) and would like to find out how effective online learning is compared to someone who studied in person at a school or university. Our target audience for this proposal is geared toward High School Graduates and University Students. During the 2020-2021 global COVID-19 lockdown, many students’ first encounters with coding/programming are done online.

From the paper published by Ada S. Kim [1], online coding platforms are becoming very popular in recent years, and there is little knowledge of their quality and effectiveness in teaching core programming principles. After analysing 30 platforms, the result suggests that most online coding platforms are still immature and do not achieve some key principles in learning the topic. Several developments are needed to show evidence that it achieves proper learning outcomes. The main problem with these online platforms is that there is very little feedback given to students. Moreover, the main structure for many of these learning platforms is to teach concepts in multiple series of checkpoints. Not much evidence shows that students fully grasp the material after these checkpoints.

### [Background Research](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/2.-Background-Research)
From the questionnaire we conducted on several UQ students, we found several people who learned programming primarily from two sources, online learning platforms (such as Udemy, Codecademy, w3schools, etc.) and educational institutions (schools/universities). From our findings, probing into these platforms, online learning platforms are mobile (but not very social). On the other hand, from observations from a university class (CSSE2310 tutorial), we found several social interactions between students and tutors (however, it is not mobile).

For our project, we want to create a social, online learning platform that weaves the social aspect of being in a tutorial class and the mobile aspect of online learning platforms. We interviewed two experts in the field of online learning: Marie Boden and Richard Smith, both lecturers in UQ and QUT, respectively. We asked what a platform would look like and the problems that need to be solved in the domain space to deliver a social-online learning experience effectively. (A detailed breakdown of the interviews are attached below)

### [Design Process Overview](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/3.-Design-Process-Overview)
The Lost At Sea team strived to follow the Interaction design lifecycle from Preece, Rogers and Sharp and the Designing for Location Dependence framework [4]. This framework divided the project into four stages; Creating Requirements, Conceptualising Interaction, Design Prototyping, Data Collection and Analysis.


The first phase of the project was creating the requirements of the identified problem space. This was to lay the 'foundation' of the design project. This involved background research on the topic and interviews with the current field experts (Richard and Marie). To solve the proposed problem space, several requirements must be met to provide a feasible product. 

![image](https://user-images.githubusercontent.com/70872692/197056890-a3d0b4fb-66a9-480d-a05f-f946d23491cb.png)

The second phase of the design process was conceptualising interaction. This phase was created to streamline the social and mobile aspects introduced into the design. The requirements of the design have already been set. However, a highlighted importance must be reflected in social interaction, emotional interaction, and interfaces of the project. This phase ties the design project to the DECO3500 course content. 

The third phase of the design process was to prototype the design using the requirements created in the first two stages. This involved multiple brainstorming sessions, low-fidelity prototyping, medium-fidelity prototyping and high-fidelity prototyping. 

![image](https://user-images.githubusercontent.com/70872692/197057024-20290e54-5366-4129-a41b-489dcf2f855a.png)

The fourth phase of the design process was user testing and data gathering. This involved subjecting the targeted audience to a pluralistic walkthrough of the prototype. The data gathered on the design was analysed and processed to provide more requirements when undertaking the design process again. 

After every phase is complete, this process was repeated for each fidelity of the prototype thus creating a refinement process and increasing the quality of the project design. Unlike many other design processes that provide a finite guideline of the design process, the Lost At Sea team intentionally chose a process that can be repeated as we believed that a repeatable process would be more effective. This also allowed for new information to be applied each time to lay a stronger 'foundation' for our prototype to be supported. 

### [User Testing, Research and Feedback](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/5.-User-Testing,-Research-and-Feedback)
According to the proposed design process, user testing and data collection were to be conducted after the completion of each prototype to create new requirements that can be implemented and improved upon in the next iteration of the prototype. The type of user testing changed throughout the project as some techniques would be less effective when applied to lower fidelity prototypes. For example, it would not be as effective to apply usability testing to the low-fidelity prototype rather than a semi-structured pluralistic walkthrough. They are similar user testing techniques but provide very different outcomes when applied to sketched prototypes as someone must support the user to highlight "clickable" and "non-clickable pages". A usability test would require too much input and influence from the interviewer that could taint or skew the data gathered. This mindset of flexible data gathering was applied throughout the semester and reflected upon at each group meeting, see [meetings](https://github.com/DECO3500-2022/Lost-At-Sea/tree/main/meetings) for more information.

**For more feedback information see Stand Up's [1](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/6.-Stand-Up-1:-Week-8) & [2](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/7.-Stand-Up-2:-Week-10)**

### [Social and Mobile Features](https://github.com/DECO3500-2022/Lost-At-Sea/wiki/8.-Social-and-Mobile-Features)
Many social and mobile design aspects have been implemented into the project's features with a clear goal to portray our team's learning of the course content. These features create social and mobile aspects such as synchronous communication, interpersonal/social communication, asynchronous communication and motivators. The initial direction of the project was actually incorrect as we focused on creating a feasible and functional product that can be fully experienced on exhibition day. This changed after discussion with tutors and a more clear goal of showcasing the unique aspects of our design that portray social and mobile computing aspects. 

## Team Contribution
**Adrian Low**
* Questionnaire for Background Research
* Hosted Meetings and ensure people attend
* Background Research
* Medium-Fidelity Prototype
* Functional High-Fidelity Prototype

**James McAuley**
* All Wiki Material, Documentation, Github
* Tried to divide the required labour
* Hosted Meetings
* Background Research
* Interview with Experts
* Low-Fidelity User Testing
* Medium-Fidelity User Testing
* High-Fidelity User Testing
* Medium-Fidelity Prototype Design
* Meeting Minutes
* Stand Up Summaries
* Sketches for Low-Fidelity Prototype

**Ferdi Sungkar**
* PowerPoint Promotional Material

**Ida Green Heglund**
* Parts of the poster

