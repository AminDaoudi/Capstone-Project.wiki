## Environment

**VMs:**

Our environment is going to be set up within the same network (at least for now). We will have the following machines. 

1. Domain Controller (Windows)
2. Mail Server (Ubuntu) - (We will look into third party mail servers)
3. Database (Ubuntu)
4. Web Server (Ubuntu)
5. Management Machine (Kali Linux)
6. Test Workstations 1 - 2 (Windows)a

**Applications:**

The applications we will use are still going to vary some may be subbed in others may be subbed out. For now our applications/tools that are going to be used are as follows: 

1. Pythons smptplib library - We will use this for creating and sending out or emails. 
2. Gmail - We will connect to our private gmail accounts that are acting as the attacker
3. Flask - This is our webserver. This is where end users will be sent if they click the phishing link. This very well will change especially in a production environment, however, the webserver itself is the easier part so we are going to focus on this later.
4. Task Schedule - We have yet to put this on some sort of automation but that is in the works and I will update as soon as we have decided on how we want to do this. 
5. Mysql Database - This database will connect to the webserver. It will tell us on the back end in logs which users have clicked on the phishing links. 
6... More tools to come as we dive deeper into this project 

## Process

**What we will do:**

Once hired we will go into an organizations network and start sending out phishing emails at random to random employees (Every employee included). These phishing emails will include a link, this is our "malicous" link (not actually malicious). However, if you click this link you will be sent to an internal webserver stating that you have been phished and you have extra training to do. Now we will have a dashboard on our end that tells us which users clicked this link. From there we are going to go one of two ways. 

1. Send out training emails on a weekly basis that covers phishing emails to those who have clicked the link

2. Create specially crafted videos of each phishing email that we send out. Whoever clicks on those links will get a video in return for education purposes of how this email was specially crafted for an end user to click on it. 

**How we will do it:**

**NOTE:** This is going off the assumption that this will all be done internally inside a network. It is very possible to do it external but for now we are keeping it internal. 

First we will copy over our webserver, database, mailserver and management server onto there network in an virtual envrinoment. From there we can start sending out these emails via our mgmt console with the scripts we have created in [[ PR #2 ]],[[ PR #3 ]],[[ PR #4 ]]. Once these emails are sent out we will have we will have our webserver running so that way if they click on these links they will be brought to this webserver. When a user visits this webserver it tracks who they are so we know exactly who clicked on the phishing link. See more about our webserver in [[PR #3]] and [[PR #4]]. 

Next we will create personalized training videos for each of our phishing emails to go over what real life attackers try to do every single day and how to avoid them OR we will create generic training videos that covers more general topic around phishing emails and what to look out for. 