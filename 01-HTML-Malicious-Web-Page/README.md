#HTML Malicious Attacks

##Contents
-the malicious html file : the html code used in the attack.
-screenshots/ : screenshots for the successful attack.

##Target
Understand how to exploit the weakness in the web browsers to execute a malicious code on the victim's machine.

##How To Use
1.launch the lestiner on the attacking machine : nc -nlvp 4444
2.put the malicious word file on a local web server or on the victims' machine.
3.open the file and accept to run the code.
4.wait for the reverse shell.

##Results
windows 7 : successful.
windows 10 : seccessful after disabling the Real-Time protection function in the windows secrity and put the microsoft edge in the internet explorer mode.
failure when enabling the security features.

##Lessons
-The modern browsers have multilayer protection.
-understanding how these security functions are working will help to evade them.