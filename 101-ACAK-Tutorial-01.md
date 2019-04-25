## Configure a ACAK instant：
Search ten words in Bing.  

## Configure sheet core_plugin：
Be in sheet core_plugin. Click Refresh button，now Plugin SS and Plugin Time can be shown。In cell "E5","E6",input "Y", click“Load 

Plugin". Now the plugins are loaded.  
![a010](https://github.com/sdupjj/ACAK/blob/master/screenshots/a010.png)
Return to sheet core_homepage, now you can see some new buttons,  they are linked to the sheets of the plugins.  
## Configure sheet core_ACAK_setup：
Be in sheet core_ACAK_setup, in cell "D12", double click。In the pop-up window, choose "PIXX_uc_a_IniExcelName", click insert. Save and 

reopen ACAK.  
![a011](https://github.com/sdupjj/ACAK/blob/master/screenshots/a011.png)

Be in sheet PIXX_s_uc_ssfp, in cell B14, it should already be the name of ACAK excel file.    
![a012](https://github.com/sdupjj/ACAK/blob/master/screenshots/a012.png)

## Configure sheet PIXX_s_uc_ssfp：
Open Chrome and Bing. Open Windows Task Manager to check the Window Name of Chrome.    
![a013](https://github.com/sdupjj/ACAK/blob/master/screenshots/a013.png)

Please input this name to cell B16 of PIXX_s_uc_ssfp. Also please put some numbers into M16，N16，O16，P16 in order to reshape the 

Chrome Window to a sure location and size.    
Configure cell M14，N14，O14，P14 in order to reshape the ACAK to a sure location and size.    
Because my screen resolution is 1366 X 768, I want to make the Chrome in the left screen and ACAK in the right screen.  
Please follow bolew picture to maintain your ACAK.  
![a016](https://github.com/sdupjj/ACAK/blob/master/screenshots/a016.png)

Do a screenshot for 17th row, screenshot area is defined by cell C17,D17,E17,F17. Pls click button "标准截图bmp 合适 20000", then check 

the sub-folder FPbenchmark if BMP file already in it.   
![a015](https://github.com/sdupjj/ACAK/blob/master/screenshots/a015.png)

## Configure sheet PI77_s_uc_inputcheckmark：
Cell "B3 to B12" all to be 1. Cell C2 is University。"C3 to C12" is what you want to search.  
![a019](https://github.com/sdupjj/ACAK/blob/master/screenshots/a019.png)

## Configure sheet core_if：
Double click cell B2，pls double click to select PIXX_uc_if_fp(........).  
![a017](https://github.com/sdupjj/ACAK/blob/master/screenshots/a017.png)

B2:PIXX_uc_if_fp "G15", "T"  
C2: "在Bing首页"  
B3:PIXX_uc_if_fp "G16"  
C3: "最后一个学校已经被查找了"    
![a018](https://github.com/sdupjj/ACAK/blob/master/screenshots/a018.png)

## Configure core_screen：
F15:"在Bing首页"  
F16:"最后一个学校已经被查找了"    

**Test》》》》》》》》》》》》》》》》》》》》》》》》》》》》》》**  
Be in PIXX_s_uc_ssfp，click "BMP图片导入到内存".   
Put Chrome（Bing）and ACAK（core_screen）as below：  
![a024](https://github.com/sdupjj/ACAK/blob/master/screenshots/a024.png)

click <kbd>Switch On One</kbd> -> <kbd>Switch On Actions</kbd> -> <kbd>Check Status</kbd>  
Observe cell G15， G16 if they are 1,0.  
Hide Chrome隐藏起来，click <kbd>Switch On One</kbd> -> <kbd>Switch On Actions</kbd> -> <kbd>Check Status</kbd>  
Observe cell G15， G16 if they are 0,0.  
![a025](https://github.com/sdupjj/ACAK/blob/master/screenshots/a025.png)
**Test》》》》》》》》》》》》》》》》》》》》》》》》》》》》》》**  

Setup right Matrix：  
![a020](https://github.com/sdupjj/ACAK/blob/master/screenshots/a020.png)

I19: PI77_uc_a_MouseReturnToExcel "Y"  
I20: PI77_uc_a_ShapeMovePageOnPageNumer 20000  
I21: PI77_uc_a_MouseMove 480, 25, 1000  
I22: PI77_uc_a_MouseClick 0, 1000  
I23: PI77_uc_a_InputPage 20000, "input"  
I24: PI78_uc_a_SleepMS 1000  
I25: PI77_uc_a_SendKeyss "~"  
J19: PI77_uc_a_MouseReturnToExcel "Y"  
J20: PI78_uc_a_SleepS 5  
J21: PI77_uc_a_PressButtonLink 20000, "Backspace", 1000  
J22: PI77_uc_a_MouseReturnToExcel "Y"  
J23: PI77_uc_a_FindAndMarkDONE "Good"  
K19: a_CloseOne  
L19: PI77_uc_a_MouseReturnToExcel "Y"  
L20: PI78_uc_a_SleepMS 2000  
Others: a_X8  

## Run：
Chrome（Bing）is on the left screen, ACAK（core_screen）is on the right screen。  
Click <kbd>1</kbd> -> <kbd>Switch On One</kbd> -> <kbd>Switch On Actions</kbd> -> <kbd>One</kbd>    
If no strange things happen,  Click <kbd>5</kbd> -> <kbd>Switch On One</kbd> -> <kbd>Switch On Actions</kbd> -><kbd>One</kbd>  

## The video
https://v.youku.com/v_show/id_XNDE0OTAyNzYxMg==.html?spm=a2h3j.8428770.3416059.1

## Tips：
Click "Info"，a black window will pop-up to show the status.  
If G16 is 1, how to make it be 0? Be in PI77_s_uc_inputcheckmark，remove all the DONE.  