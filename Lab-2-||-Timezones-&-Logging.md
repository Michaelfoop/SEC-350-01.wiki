# Network Diagram Updated


****

# Time Settings for Operating Systems

## xubuntu

Going into **/etc/rsyslog.conf** via nano, scroll down until you find this line and then comment it out
<br>

<img width="901" height="640" alt="image" src="https://github.com/user-attachments/assets/bbdcc5a2-11ed-4175-a7a8-802ffcd0fe24" />
<br>
<br>
This will add time to the logs
<br>
<br>
<img width="693" height="99" alt="image" src="https://github.com/user-attachments/assets/7d1cdb3f-7e21-42ff-b6e0-0051cc2146ed" />


## Linux

Going into **/etc/rsyslog.conf** via nano, scroll down until you find this line and then comment it out
<br>

<img width="1033" height="513" alt="image" src="https://github.com/user-attachments/assets/181a63c1-f60e-441e-8665-74cb77e79641" />
<br>
<br>
This will add time to the logs
<br>
<br>
<img width="818" height="165" alt="image" src="https://github.com/user-attachments/assets/0b59a482-ee1b-4583-8d11-6f568d70e10c" />


****

# VYOS


## Logging authpriv messages

```
vyos@fw1-michael:"$ conf
[edit]
vyos@fw1-michael# set system syslog remote 172.16.50.5 facility authpriv level info
[edit]
vyos@fw1-michael# commit
[edit]
vyos@fw1-michael# save
[edit]
vyos@fw1-michael# exit
```