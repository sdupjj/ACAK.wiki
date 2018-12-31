### Please make sure you have try to follow ACAK Core quick start at first.  
https://github.com/sdupjj/ACAK/wiki/015-Quick-Start-For-ACAK-Core
## 0. Idea of ACAK
ACAK Core is very simple program. Size(Less than 300 Kb) is very mini. The logic of ACAK Core is very simple, too.  
1.  Doing something when ACAK opened, doing something when ACAK closed.  
Pls click this link to learn more:  
https://github.com/sdupjj/ACAK/wiki/022-ACAK-Setup
2.  Doing something when One fired, doing something when One finished. 
Pls click this link to learn more:
https://github.com/sdupjj/ACAK/wiki/021-Engine-Setup 
3.  One engine mechanism (a loop :  Detecting environment => Deciding which bundle of actions should run =>  Run these actions )  

## 1. Let's switch to sheet "core_screen".  
![](https://github.com/sdupjj/ACAK/blob/master/screenshots/core_screen%20-%202.png)
  
1. Area 1 is to display current status of ACAK. 2 values : Green/"Done" and Red/"Working".  
2. Area 2 is to display the "V" above the selected column in M01.  
3. Area 3 is M00. It is to show how many loops One Engine has run in different columns. We can set the maximum for total run times and repeat run times for a column.  
4. Area 4 is M01. After area 7 get the reslut , ACAK will find the availabe column in M01.  
5. Area 5 is M02. Since Area 4,  ACAK will find the availabe column in M02. Then ACAK will run the related  actions in right column of M02.  
6. Area 6 is to show how many loops One Engine can run after fired/ how many loops One Engine have run after ACAK Core.xlsm opened / how many loops One Engine have run after fired. 
7. Area 7 is to linked with variant interface detective sensors.(three result, Green/1 ; Red/0 ; Gray/0)  
8. Area 8 is buttons. "One" is to fire the One Engine. "Check status" is to run Area 7 / IFs one time. "*PS1" & "*PS2" is to show the comments. "Close" is to close the comments. "1","2"..."1000" is to setup the One Engine loop times.




 