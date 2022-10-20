The issues that being consider this week:
Although the technology of emotional perception can be realized, it is too difficult for us, and how to simulate it is something we need to consider.

How to choose a feasible hardware solution to process data and control feedback output?


Limitation: 
1. No budget  
2. Lack of knowledge about sensor

In our ideation process, we think that voice is an external expression of emotion, and people have different volumes and tones in different situations. Many studies have also tried to judge emotion by the tone of speech and achieved good results(Amlerová,  J.,2017; Wang,  2015), so we think it is reasonable to simulate emotion detection through sound detection. 

Because four members of our team have completed or are taking courses about Arduino, so Arduino is familiar hardware for us, and Arduino itself is designed for beginners. Some Arduino models have integrated sensors to facilitate our functional deployment.

After considering the processing power of Arduino, we realize that our voice detection needs to be more simplified, but this simplification can no longer fully achieve the decided function, so it will still be a simulation, so we decided to use the decibel size of speech to simulate the judgment mechanism of emotional ups and downs. What is clear is that the decibel level of a person's voice is low when they are depressed. The opposite is true when a person is feeling angry, the decibel level is very high. So we can monitor the difference in decibels between these two emotions to simulate the emotion detection function.

At Studio, our team member introduced his experience with lilypad, considering that lilypad integrates a variety of sensors. The accelerometer and light sensor can be used to simulate touch interaction.

We will use Arduino Lilypad to implement the function because we have learned how to use it in our previous courses. 
![WechatIMG332](https://user-images.githubusercontent.com/111407761/193953478-a88df835-cd36-462e-a696-8ce95550265c.jpeg)







Amlerová, J., Laczó, J., Nedelska, Z., Parizkova, M., Vyhnalek, M., Zhang, B., Andel, R., Sheardova, K., & Hort, J. (2017). RECOGNITION OF EMOTIONS FROM VOICE IN MILD COGNITIVE IMPAIRMENT AND ALZHEIMER’S DISEASE DEMENTIA. Alzheimer's & Dementia, 13(7), P1148–P1148. https://doi.org/10.1016/j.jalz.2017.06.1677


Wang, W.-C., Chien, C. S., & Moutinho, L. (2015). Do you really feel happy? Some implications of Voice Emotion Response in Mandarin Chinese. Marketing Letters, 26(3), 391–409. https://doi.org/10.1007/s11002-015-9357-y


