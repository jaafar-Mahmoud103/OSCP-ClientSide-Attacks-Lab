#OSCP journey Client-Side-Attacks

##Overview
this repository document my practical journey in understanding,learning, and practice Client-Side-Attacks as a part of my preperations to the OSCP certificates.The target is to understand how to exploit user interaction in order to exploit systems, with focusing on the differents between the windows versions and the affects of the security settings.

##What I did
-Malicious HTML attack against both the InternetExplorer and MicrosoftEdge.
-Word Macros attack to get a reverse shell.
-Object Embedding in the office documents.
-Testing on windows 7 and windows 10.

##Lessons

###the differences between windows 7 and 10
in windows 7 : it's enough to disable the firewall to get a seccessful attack.
in windows 10 : we have to disable the firewall,Real-Time security protection feature,turnning the microsoft edge into internet explorer mode and disable some security features in the browsre.

###how the security settings affect
when disabling the security features,all attacks are successful.
when one security feature is enabled the attacks won't success.


##execution statements
###1.Malicious HTML attack
success screenshots
./01-HTML-Malicious-Web-Page/screenshots
README file
./01-HTML-Malicious-Web-Page/README.md

###2.Microsoft Word attack
success screenshots
./02-MicroSoft-Word-Macros/screenshots
README file
./02-MicroSoft-Word-Macros/README.md

###3.Object Embedding
success screenshots
./03-MicroSoft-Word-ObjectEmbedding/screenshots
README file
./03-MicroSoft-Word-ObjectEmbedding/README.md
How to embed the object into the word file
./03-MicroSoft-Word-ObjectEmbedding/Using.txt


##Environment Settings

###Attacking Machine(kali linux)
version : kali linux 2024.4
tools : netcat
lestiner launching : nc -nvlp 4444

###victim's machine (windows 10)
version : windows 10 pro,64 bit
edited settings : 
	microsoft office 2007
	windows firewall disabled
	Real-Time protection disabled
	microsoft edge security features disabled

###victim's machine (windows 7)
version : windows 7 pro ,64 bit ,service pack 1
edited settings : windows firewall disabled


##My next steps
-evade windows defender without disabling it.
-use obfuscation technics to hide the code.
-try Client-Side attacks against linux/mac.
-merge these technics in a complete exploit scinareos.

##Contact Me
GitHub : https://github.com/jaafar-Mahmoud103
LinkedIN : https://www.linkedin.com/in/jaafar-mahmood-27470b292/
WhatsAPP : +963962700244
Telegram : +963932906383