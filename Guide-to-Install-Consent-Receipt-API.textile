Deploy client and server side code base and web server into Heroku:

1.) Deploy Git command line: download the dmg file from  
	http://git-scm.com/download/mac

2.) Get the client and server side code onto your local machine’s working directory of your choice  from the Repo of Project Owners Choice	

<img width="619" alt="screen shot 2015-12-07 at 1 31 57 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636002/dc4457ee-9ce7-11e5-9e92-deffa1e41d1f.png">
	
3.) Use cd command to go into  CISWG/ConsetReceipt/mvcr

4.) Now, we’ll make ‘mvcr’ as a local git repository (and later we will push them into remote) using git init command, as follows:

<img width="637" alt="screen shot 2015-12-07 at 1 36 00 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636004/e03facae-9ce7-11e5-8411-84175571e6d0.png">

5.) Add a file named called Profile into mvcr directory with the following line on the top

web: 	node server.js
 
6.) commit your repository but they are still in local repo:

<img width="540" alt="screen shot 2015-12-07 at 1 36 16 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636007/e459e6ba-9ce7-11e5-8706-848ef0e607be.png">

7.) Create a git account if you dont already have one. Create a heroku account if you dont already have it. Download Heroku toolbelt from the location below:

https://toolbelt.heroku.com/

8.) From mvcr directory where you currently are, login into heroku 

<img width="378" alt="screen shot 2015-12-07 at 1 36 21 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636009/e9371414-9ce7-11e5-9144-456a5564af01.png">

9.) Create heroku remote with git called ‘heroku-mvcr’ 

10.) Push committed repo into that remote

<img width="653" alt="screen shot 2015-12-07 at 1 40 52 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636014/ee99a8a4-9ce7-11e5-96ca-8ec9a4b217f7.png">

11.) Url to your App:
Example: https://boiling-caverns-7193.herokuapp.com

12.) Make sure at least one instance of your just deployed server is running by applying the following command:

<img width="634" alt="screen shot 2015-12-07 at 1 41 02 pm" src="https://cloud.githubusercontent.com/assets/8837791/11636019/f1e17c08-9ce7-11e5-8cc5-0db24f68d72d.png">

13.) Create a Consent receipt to test that deployment is working at:
https://boiling-caverns-7193.herokuapp.com
