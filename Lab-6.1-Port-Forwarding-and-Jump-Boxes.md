im gonna write stuff here later


Redo process for accidentally installing a new wazuh agent rather than deploying a new agent

First do this on jump
<img width="936" height="169" alt="image" src="https://github.com/user-attachments/assets/518d07ba-a3b5-4616-b47a-a5bcce461cfb" />

Or 
<img width="766" height="363" alt="image" src="https://github.com/user-attachments/assets/8ad20615-907b-4f2b-857f-df5cd7f62f1f" />


And then do this on mgmt01
<img width="861" height="96" alt="image" src="https://github.com/user-attachments/assets/c4755db1-4811-4d53-8e5a-e9230debf6ca" />
**ONLY UP TO THE END OF THE HTTPS LINK, dont type the sudo bash command**


Put it into jump with 
scp wazuh-agent-4.3.11.deb michael@172.16.50.4:


Then do this
<img width="927" height="430" alt="image" src="https://github.com/user-attachments/assets/8f61bf3b-92a9-4188-860a-d0111fcd534a" />

Then do this on jump or something like that
<img width="470" height="154" alt="image" src="https://github.com/user-attachments/assets/3a7d1e47-7a54-46c7-b5c7-125c0b152c58" />

And it should be good to go
