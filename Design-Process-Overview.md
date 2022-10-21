

![poster](https://user-images.githubusercontent.com/90046643/196353545-333bfd94-94e8-4788-b9cc-61b5d7232d1a.jpg)

![framework](https://user-images.githubusercontent.com/89175460/197103301-56084c67-1dbe-4eb1-bb29-fa0e1fd1a278.PNG)

Source: http://designforlocation.org/nodes.html


# Design Framework: Design For Location Dependence.
![diagram](https://user-images.githubusercontent.com/90046643/197106795-a156ae7a-7f26-42f9-b82f-54a025d8a39f.png)
# Identify Problem Space & User needs(motivations, aims)
## Findings from Academic Studies(inspiration)
Our ability to empathise is central to our existence as human beings. It has contributed greatly to our evolution as a species and remains key to our relationships with family, friends and colleagues. (Camilo et al.,2022) Long-distance couples in particular often face challenges in maintaining their relationships, as computer-mediated communication tools often support only limited relationship-maintaining behaviours.(Lillian Yang et al. 2020)

14 million couples define themselves as a having a long distance relationship and 40% of long-distance relationship ends with a break-up(longdistancerelationshipstatistics, n.d.). 
### LDRR relies on "couple technologies" and we had reviewed many of them:
* Kissenger: https://doi.org/10.1016/j.ijhcs.2014.05.004
* FurFur: https://doiorg.ezproxy.library.uq.edu.au/10.1145/2851581.2892313
* Couple Space: Phone app
* Pocket Bot: https://doi.org/10.1145/3479589
* Telepresence Robots & Smart Hometools: https://doi-org.ezproxy.library.uq.edu.au/10.1145/3357236.3395467
* Smart Pillow: https://2020.design-united.nl/day-1-hybrids/the-making-of-a-smart-pillow/<br />
Among the existing couple technology, technology that could provide somewhat of a physical presence of each other, especially those which could pass on emotional value(Kissenger, Pocket Bot), are deemed to be more effective than other technologies.<br />
### User needs that brought up in above literatures(People):
* Joint Activity 
* Physical interaction 
* Emotional value
* Mobile
* Provide sense of security<br />
On the other hand, Sanya Taneja and her colleague ran a test with 40 people aged between 18-25 years old, and they found that young adults lovers who are physically distant from each other tend to have a lower level of trust compared to other couples(Taneja & Goyal, 2020). According to Rempel et al., trust is one of the most important elements in maintaining close relationships(Rempel et al., 1985). Now, the question for us has evolved to what system we can provide to distant couples so they can make them trust each other, providing each other a sense of security and emotional value. At the same time, physical interaction should also take place.<br />
Until now, we can roughly picture what we want to design. So we went on to investigate user needs with actual target users.
## Surveys & interviews
We interviewed five couples who had or were in a long-distance romantic relationship. When asked what could be the key to maintaining a long-distance relationship, all of them chose to meet in person. And when asked if they have any daily routines to do to maintain the relationship, 4 of them indicated that they always have video chat with each other before/in the bed.  (details in week 6,7,8 wiki)  

# Derived problem space and potential design opportunities 
Texting and video chatting could meet the basic demand of communication between couples. However, having a relationship is about keeping each other company, physically being there for each other, and providing emotional value when she(he) feels uncomfortable. Just like Stafford and his colleague indicated in 2006, "frequent physical colocation is often assumed to be essential to developing successful (i.e., satisfying and stable) romantic relationships"(Stafford & Canary, 2006).<br />

Reflecting on the research, the current couple technology market leaves a gap in addressing such issues, where our design opportunity lies in.
   

# Design iterations
## Why the pillow?(Site)
Time in bed is one of the most private times for people, which is also the most relaxed time of the day. Academic studies indicated that having a deep, quality open-hearted conversation would help to maintain a close relationship, while our previous user research indicated that most LDR couples tend to have a bedtime chatting session. Therefore, a pillow was the best choice for us to implement the system since it is not only location specific but also could provide a sense of belonging and companionship.  <br /> 
## Emotional Perception(Nodes&Theme)
In response to the user needs, we decided to integrate an emotional perception function into our system to avoid emotional misjudgment of one party against the other due to interference from circumstance factors or missing information in the transmission process(Vincenza Tudini,2015; Wang, N.,2017). To simulate this function in our stage, we think that voice is a good choice because it is an external expression of emotion, and people have different volumes and tones in different situations. Many studies have also tried to judge emotion by the tone of speech and achieved good results(Amlerová, J.,2017; Wang, 2015), so we think it is reasonable to simulate emotion detection through sound detection. 

## Remote Interaction(Nodes&Theme)
Many studies have pointed out physical interaction's importance in maintaining close relationships(Saadatian et al., 2014, Stafford & Canary, 2006). That's why we decided to include a remote interaction function in our system. Reflecting on couple of technologies like Kissenger and telerobot, it is evident that it is not how big the interaction is but how intimate the interaction is perceived. Therefore, we chose to use a vibrating sensor in our system, which could be used for intimate interactions like massages.

## Desired Outcome(Outcomes)
By using our system, distant couple can have samll but intimate interactions and become more emotionally valuable for each other, hence maintain relationship.

## First Prototype(Resources & tools)
![微信图片_202210181428332](https://user-images.githubusercontent.com/90046643/196457368-d4c727f8-1147-4b24-908b-119a58a881ed.jpg)
<br />
The picture above is the prototype that we have made. We choose an Arduino board with a touch sensor and a servo motor to implement the idea because they are relatively mature hardware platforms and easy to learn. Also, the whole system is small and can be easily embedded with a pillow without sabotaging the comfort. <br />
However, after testing, the servo motor could not vibrate at the level we expected, and the touch sensor was not sensitive enough to realize the function. So we had no choice but to give up on this prototype. However, the combination of an Arduino board and small sensors is a workable solution, and it just needs to be replaced with other sensors.   

## Second Prototype(Resources & tools)
![微信图片_202210181428333](https://user-images.githubusercontent.com/90046643/196457527-efb40feb-8446-4e9e-8673-59437304b226.jpg)<br />

The picture above is our second prototype, which is achieved through a light sensor and rotor motor. After finishing some tests, the rotor motor met our expectations. However, the light sensor could not do so. Therefore, we ditched the light sensor and started looking for another type of sensor for the next iteration. 

## Final Prototype(Resources & tools)
![微信图片_202210181428334](https://user-images.githubusercontent.com/90046643/196457585-f6fad3d0-1122-4157-a5ba-a03644a45b35.jpg)<br />
At the third prototype, which is also our last prototype, we think that voice is an external expression of emotion, and people have different volumes and tones in different situations. Many studies have also tried to judge emotion by the tone of speech and achieved good results(Amlerová, J.,2017; Wang, 2015), so we think it is reasonable to simulate emotion detection through sound detection. Therefore, we switched to using an ultrasonic distance sensor, and the test results of the whole system finally met our expectations. <br />
Here's the link to the video of the final prototype<br />
https://drive.google.com/file/d/1kw834AwkFTi-ayBSi1547G0x3simyW5-/view?usp=sharing


# User Evaluation

![微信图片_202210181428335](https://user-images.githubusercontent.com/90046643/196583554-b064a8ad-79dc-445b-a7ac-c8edbe3b3e26.jpg)

After testing the function of the prototype, we recruited participants to test our products' usability. 
## System Usability Scale(SUS)

The System Usability Scale is technology-independent and sample size-independent. It invites users to fully experience the system first, then fills out the scale we had given them. In this case, we invited seven users (four men and three women) between the age of 18-25 who had or were in a long-distance relationship to use our prototype. Afterward, we asked them to fill out the classic 10-item SUS questionnaire with five response options.

![Screenshot 2022-10-19 012907](https://user-images.githubusercontent.com/90046643/196502799-a6f1b18b-554a-4096-ae7b-f20d0d461f96.jpg)
![Screenshot 2022-10-19 012953](https://user-images.githubusercontent.com/90046643/196502812-d71fc59b-4702-4538-9a1a-f1ace2cbd128.jpg)<br />
### Test results and analysis
![SUS RESULT1](https://user-images.githubusercontent.com/90046643/196503339-1a9b8f18-92cf-4d35-9d22-7f8c7fc14580.jpg)<br />

As it is shown in the picture above, we can see that 5 out of 7 people achieved a grade over 68. According to Jeff Sauro's graph, 5 out of the seven people achieved a good grade in the SUS useability test(Jeff Sauro, n.d.). Overall, our prototype had good perceived usability in this test session.<br /><br />
![Box Plot](https://user-images.githubusercontent.com/90046643/196503358-37b17208-3ebd-47d9-9488-da3ecf91a4c9.png)<br />

By calculating the average score for each question, we created The box plot of responses. By looking at the Box Plots graph, we have the following findings:<br />
Firstly, box for questions 3 and 4 are relatively longer than others, which indicates that user feedback was not consistent. In contrast, boxes of questions 5 and 9 are the shortest, so it is obvious that users had consistent feedback for them. By looking at the box for questions 5, 7, 8, and 9, the shape is almost in a line, which indicates that all users are consistent with their attitude towards these aspects of our prototype. And by cross-checking with the ten questionnaires, it can be analyzed that our prototype is easy to use for beginners. 

## Interview

After users had played with the prototype and were familiar with the concept, we interviewed them about their opinion of the system, reflecting on their user experience with it. <br />
As a result, 6 out of 7 people said that this system might help long-distance romantic relationships by improving their communication and enabling their loved ones to know them better.<br />
![interview 2 data](https://user-images.githubusercontent.com/90046643/196616783-da0b1d28-2417-4a2a-9009-6990e775500b.jpg)<br />
However, there is also some excellent advice on how to expand the function; for example, participants said that they might not use the pillow if there had been serious conflicts between them. This actually inspired us that maybe we can make two kinds of a pillow, one for a man and one for a woman. Or integrate the system into smaller objects that could be carried around. <br />
Overall, according to the results of user tests, it is believed that our prototype has approached the solution to the problem space through a novel path.      



# Work Distribution
Zhongyang Zheng: I took on the role of project manager during the semester. Early in the project, I developed a rigorous project schedule in addition to gathering literature that would be helpful in the problem space. Through the detailed schedule, I helped the team understand the project requirements, the core questions for the questionnaires and interviews, the audience for the product, and the basis for the prototype. As we moved forward with the project, I gathered many meaningful results from the questionnaires and interviews and helped the group reach key conclusions. During the stand ups, I have designed a portion of the PowerPoint explaining the group's goals, design process, and future plans. In meetings or with tutors, I recorded important information each time to help the group review and reflect. In the final presentation, I talked about the social and mobile attributes of the project and also clearly expressed the business advantages of the project. In the documentation, I wrote the process and conclusions of the questionnaires and interviews, a brief overview of the group's progress each week, how to deal with problems when encountered, and so on.<br />

Puyao Wang： In charge of the project in the early stages of the literature as well as similar products to investigate—questionnaire design, delivery, return, and data analysis before product iteration. Also, find potential customers with experience in long-distance relationships to conduct one-on-one interviews and summarize them. In the follow-up stand-up presentation, I was responsible for creating part of the PowerPoint, explaining the findings of our project through the preliminary research, and summarizing them. Conducted a second interview and simple user survey after the product was in the design phase, which helped the product team to make changes to the product design. The final presentation is responsible for the presentation and for adding to the weekly wiki to ensure that the group's work is accurately uploaded.
<br /><br />

Pinyuan Wang: Did literature review and research in early stage. Host late interviews and user tests, analyzed data to find pros and cons of the design. Participated in the team presentation script writing. Drawn a storyboard to demonstrate user scenarios. Designed and finished the wiki design process page.  

Wanqi Yang: Literature research to demonstrate the feasibility and effectiveness of the project through literature investigation, and explore relevant theories to guide the iteration of the project. Participated in the project presentation, speech and manuscript writing. Participated in early user testing. Completed the hardware development and iteration with Jianing Wu, and finally finished the physical computing prototype for evaluation.

Chaoya Zhang: The presentation and study of problem spaces and related literature research. Positioned our product by studying similar products. User testing of the prototype. Answered questions and added answers in the stand up and exhibit. Completed the creation and design of posters to help make our exhibit and wiki more summarisable and clear.

Jianing Wu: The problem space was researched to help the group determine the direction of the semester project. Implemented the basic functions of the smart pillow using an Arduino board and sensors. Worked with Wanqi Yang to solve the hardware problems encountered in the prototype iteration. Participated in the project demo and was responsible for the introduction and demonstration of the prototype features. Recorded the weekly work progress and was responsible for part of the Wiki documentation.

# References
Amlerová, J., Laczó, J., Nedelska, Z., Parizkova, M., Vyhnalek, M., Zhang, B., Andel, R., Sheardova, K., & Hort, J. (2017). RECOGNITION OF EMOTIONS FROM VOICE IN MILD COGNITIVE IMPAIRMENT AND ALZHEIMER’S DISEASE DEMENTIA. Alzheimer's & Dementia, 13(7), P1148–P1148. https://doi.org/10.1016/j.jalz.2017.06.1677<br /> 
Jeff Sauro, P. D. 5 ways to interpret a sus score. https://measuringu.com/interpret-sus-score/ (accessed Oct 19,  2022).<br /> 
Long Distance Relationship Statistics. (n.d.). Retrieved October 18, 2022, from https://www.longdistancerelationshipstatistics.com/ <br />
Rempel, J. K.; Holmes, J. G.; Zanna, M. P. Trust in Close Relationships. Journal of Personality and Social Psychology 1985, 49 (1), 95–112.<br /> 
Rojas, C., Zuccarelli, E., Chin, A., Patekar, G., Esquivel, D., &amp; Maes, P. (2022). Towards enhancing empathy through emotion augmented remote communication. CHI Conference on Human Factors in Computing Systems Extended Abstracts. 454(1-9),https://doi.org/10.1145/3491101.3519797 
Saadatian, E.; Samani, H.; Parsani, R.; Pandey, A. V.; Li, J.; Tejada, L.; Cheok, A. D.; Nakatsu, R. Mediating Intimacy in Long-Distance Relationships Using Kiss Messaging. International Journal of Human-Computer Studies 2014, 72 (10-11), 736–746. <br />
Stafford, L.; Canary, D. J. Equity and Interdependence as Predictors of Relational Maintenance Strategies. Journal of Family Communication 2006, 6 (4), 227–254. <br />
Vincenza Tudini (2015) Extending Prior Posts in Dyadic Online Text Chat, Discourse Processes, 52:8, 642-669, DOI: 10.1080/0163853X.2014.969138
https://doi.org/10.1080/0163853X.2014.969138<br />
Wang, N., Ahn, J. and Boulic, R., 2017. Evaluating the Sensitivity to Virtual Characters Facial Asymmetry in Emotion Synthesis. Applied Artificial Intelligence, 31(2), pp.103-118.
https://doi.org/10.1080/08839514.2017.1299983<br />
Taneja, S., & Goyal, P. (2020). Impact of Physical Proximity in Romantic Relationships on Trust, Commitment and Relationship Satisfaction among Young Adults. Indian Journal of Mental Health, 7(1), 15-20.
Yang, L., &amp; Neustaedter, C. (2020). An autobiographical design study of a long distance relationship. Proceedings of the 2020 ACM Designing Interactive Systems Conference. pp.129-141，https://doi.org/10.1145/3357236.3395467 
http://designforlocation.org/nodes.html