In this agile development process, testing is constantly followed.In order to reduce testing costs, we chose to automate as many tests as possible. For testing framework, we choose selenium automation + pytest testing framework. Through the encapsulation of objects as well as elements, the reuse rate of test code can be improved and some advanced functions such as logging, reporting and email can be assembled. In addition to this, the use of flexible PageObject design pattern to improve the maintainability of elements and other data, elements change, just need to update the configuration file.<br/>
**Test frame structure**:<br/>
![@5T RMF7$FICMU_EI 438W](https://user-images.githubusercontent.com/80456998/167662457-1a492b24-f5d5-44b1-ae41-f2a5ee71256b.png)
<br/>
In order to make the test results more clear and beautiful to display, we use allure as a platform to visualize the test results.<br/>
**Test results display**:<br/>
![t1](https://user-images.githubusercontent.com/80456998/167663855-e99f6092-b2d6-47d2-a2f1-0583535d674b.png)
<br/>
![t2](https://user-images.githubusercontent.com/80456998/167664182-9e81df3b-c46e-45b9-a192-8a6c339574d0.png)

