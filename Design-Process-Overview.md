

![poster](https://user-images.githubusercontent.com/90046643/196353545-333bfd94-94e8-4788-b9cc-61b5d7232d1a.jpg)
# Identify Problem Space & User needs
## Long-distance relationship statistics: 
14 million couples define themselves as a having a long distance relationship and 40% of long-distance relationship ends with a break-up(longdistancerelationshipstatistics, n.d.). Alough 
## Findings from Academic Studies
### LDRR relies on "couple technologies" and we had reviewed some of them:
* Kissenger: https://doi.org/10.1016/j.ijhcs.2014.05.004
* FurFur: https://doiorg.ezproxy.library.uq.edu.au/10.1145/2851581.2892313
* Couple Space: Phone app
* Pocket Bot: https://doi.org/10.1145/3479589
* Telepresence Robots & Smart Hometools: https://doi-org.ezproxy.library.uq.edu.au/10.1145/3357236.3395467
* Smart Pillow: https://2020.design-united.nl/day-1-hybrids/the-making-of-a-smart-pillow/<br />
Among the existing couple technology, technology which could provide somewhat a physical presence of each other, especially those which could pass on emotional value(Kissenger, Pocket Bot) are deemed to be more effective than other technologies.<br />
### User needs that brought up above literatures:
* Joint Activity 
* Physical interaction 
* Emotional value
* Mobile
* Provide sense of security<br />
On the other hand, Sanya Taneja and her colleague ran a test with 40 people who aged between 18-25 years old, and they found that young adults lovers who are physcially distant from each other, tend to have a lower level of trust compared to other couples(Taneja & Goyal, 2020). According to Rempel et al, trust is one of the most important element in maintaing close relationships(Rempel et al., 1985). Now, the question for us has evolved to what system we can provide to distant couples so they can make them trust each other, providing each other a sense of security and emotional value. At the same time, physical interaction should also take place.<br />
Up until this point, we can roughly picture what we want to design. So we went on to investigate user needs with actual target users.
## Surveys & interviews
We interviewed 5 couples who had or were in a long-distance romantic relationship. When being asked what could be the key to maintain a long distance relationship, all of them chose meet in person. And when being asked if they have any daily routines to do to maintain the relationship, 4 of them indicated that they always have a video chatting with each other before/on bed.    

# Derived problem space and potential design opportunities 
Texting and video chatting coould meet the basic demand of communication between couples. However, having a realtionship is about keeping each other company, physically being there for each other and provide emotional value when she(he) feels uncomfortable. Just like Stafford and his colleague indicated in 2006, that "frequent physical colocation is often assumed to be essential to developing successful (i.e., satisfying and stable) romantic relationships"(Stafford & Canary, 2006).<br />
Reflecting on the research, current couple technology market leaves a gap in addressing such issues, where our design opportunity lies in.
   

# Design iterations
## Why the pillow?
Time in bed is one of the most private times for people, which is also the most relaxed time of the day. Academic studies indicated that having a deep, quality open-hearted conversation would help to maintain a close relationship, while our previous user research indicated that most LDR couples tend to have a bedtime chatting session. Therefore, a pillow was the best choice for us to implement the system since it is not only location specific but also could provide a sense of belonging and companionship.  <br /> 
## First Prototype
![微信图片_202210181428331](https://user-images.githubusercontent.com/90046643/196457360-6f3fb0a8-1bb0-4fa2-b3ad-01427cc2cdc4.jpg)
![微信图片_202210181428332](https://user-images.githubusercontent.com/90046643/196457368-d4c727f8-1147-4b24-908b-119a58a881ed.jpg)
![微信图片_20221018142833](https://user-images.githubusercontent.com/90046643/196457371-7d027535-81d7-4617-b7a2-692675343ada.jpg)<br />
The picture above is the prototype that we have made. The reaseon that we choose arduino board with a touch sensor and a servo motor to implement the idea is that they are relatively mature hardware platform and easy to learn. Also, the whole system is in a small size which can be easily embedded with a pillow without subtaging the comfort. <br />
However, after testing, the servo motor can not vibrate in the level that we expected, and the touch sensor was not sensitive enough to realize the function. So we had no choice but to given up on this prototype. However, the combination of arduino board and small sensors are a workable solution, it is just we need to replace with other sensors.   

## Second Prototype
![微信图片_202210181428333](https://user-images.githubusercontent.com/90046643/196457527-efb40feb-8446-4e9e-8673-59437304b226.jpg)<br />
The picture above is our second prototype and it is achieved through the combination of light sensor and rotor motor. After finsihed some tests, the rotor motor meet our expectation, however, the light sensor could not do so. Therefore, we ditched the light sensor and started looking for other type of sensor for the next iteration. 

## Final Prototype
![微信图片_202210181428334](https://user-images.githubusercontent.com/90046643/196457585-f6fad3d0-1122-4157-a5ba-a03644a45b35.jpg)<br />
At the third prototype, which is also our last prototype, we switched to use a ultrasonic distance sensor, and test results of the whole system finally meet our expectation. <br />
Here's the link to the video of the final prototype<br />
https://drive.google.com/file/d/1kw834AwkFTi-ayBSi1547G0x3simyW5-/view?usp=sharing


# User Evaluation

![微信图片_202210181428335](https://user-images.githubusercontent.com/90046643/196583554-b064a8ad-79dc-445b-a7ac-c8edbe3b3e26.jpg)

After testing the function of the prototype, we decided to test its usability. 
## System Usability Scale(SUS)
System Usability Scale, is a technology-independent and sample size-independent. What it does is basically invites users to fully experience the system first, then fill out the scale that we had given them. In this case, we invited 7 users (4 men and 3 women) between the age of 18-25 who had or were in a long-distance relationship to use our prototype. Afterward, we asked them to fill out the classic 10-item SUS questionnaire with 5 response options.
![Screenshot 2022-10-19 012907](https://user-images.githubusercontent.com/90046643/196502799-a6f1b18b-554a-4096-ae7b-f20d0d461f96.jpg)
![Screenshot 2022-10-19 012953](https://user-images.githubusercontent.com/90046643/196502812-d71fc59b-4702-4538-9a1a-f1ace2cbd128.jpg)<br />
### Test results and analysis
![SUS RESULT1](https://user-images.githubusercontent.com/90046643/196503339-1a9b8f18-92cf-4d35-9d22-7f8c7fc14580.jpg)<br />
As it is shown in the picture above, we can see that 5 out of 7 people achieved a grade over 68.  According to Jeff Sauro's graph, 5 out of the 7 people achieved a good grade in the SUS useability test(Jeff Sauro, n.d.). Overall, our prototype had good perceived usability in this test session.<br /><br />
![Box Plot](https://user-images.githubusercontent.com/90046643/196503358-37b17208-3ebd-47d9-9488-da3ecf91a4c9.png)<br />
By calculating the average score for each question, we created The box plot of responses. By looking at the Box Plots graph, we have the following findings:<br />
Firstly, box for question 3 and 4 are relatively longer than others, which indicates that user feedback was not consistent. In contrast, boxes of questions 5 and 9 are the shortest, so it is obvious that users had consistent feedback for them. By looking at the box for question 5, 7, 8, and 9, the shape is almost in a line, which indicates that all users are consistent with their attitude towards these aspects of our prototype. And by cross-checking with the 10 questionnaires, it can be analyzed that our prototype is easy to use for beginners. 

## Interview
After users have had played with the prototype and familiar with the concept, we interviewed them about their opinion of the system reflecting on their user experience with it. <br />
As a result, 6 out of 7 people said that this system may help long-distance romantic relationship by improving their communication, and enable their loved one to know them better.<br />
However, there are also some really good advices on how to expand the fucntion, for example there are participants saying that they might not use the pillow if there had been serious conflicts between them. This actually inspired us that maybe we can make two kinds of pillow, one for man and one for woman. Or intergate the system into smaller objects that could be ccarried around. <br />
Overall, according to the results of user tests, it is blieved that our prototype has approached the solution of the problem space thgouh a novel path.      

![interview 2 data](https://user-images.githubusercontent.com/90046643/196616783-da0b1d28-2417-4a2a-9009-6990e775500b.jpg)<br />

# Work Distribution


# References
Jeff Sauro, P. D. 5 ways to interpret a sus score. https://measuringu.com/interpret-sus-score/ (accessed Oct 19,  2022).<br /> 
Long Distance Relationship Statistics. (n.d.). Retrieved October 18, 2022, from https://www.longdistancerelationshipstatistics.com/ <br />
Rempel, J. K.; Holmes, J. G.; Zanna, M. P. Trust in Close Relationships. Journal of Personality and Social Psychology 1985, 49 (1), 95–112.<br /> 
Stafford, L.; Canary, D. J. Equity and Interdependence as Predictors of Relational Maintenance Strategies. Journal of Family Communication 2006, 6 (4), 227–254. <br />
Taneja, S., & Goyal, P. (2020). Impact of Physical Proximity in Romantic Relationships on Trust, Commitment and Relationship Satisfaction among Young Adults. Indian Journal of Mental Health, 7(1), 15-20.