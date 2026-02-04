# Network Diagram Updated

<img width="716" height="669" alt="image" src="https://github.com/user-attachments/assets/3f95b103-d63a-445b-a03d-176d68032370" />


****

# Time Settings for Operating Systems

## xubuntu

Going into **/etc/rsyslog.conf** via nano, scroll down until you find this line and then comment it out
<br>

<img width="600" height="440" alt="image" src="https://github.com/user-attachments/assets/bbdcc5a2-11ed-4175-a7a8-802ffcd0fe24" />
<br>
<br>
This will add time to the logs
<br>
<br>
<img width="693" height="99" alt="image" src="https://github.com/user-attachments/assets/7d1cdb3f-7e21-42ff-b6e0-0051cc2146ed" />


## Linux

Going into **/etc/rsyslog.conf** via nano, scroll down until you find this line and then comment it out
<br>

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/181a63c1-f60e-441e-8665-74cb77e79641" />
<br>
<br>
This will add time to the logs
<br>
<br>
<img width="818" height="165" alt="image" src="https://github.com/user-attachments/assets/0b59a482-ee1b-4583-8d11-6f568d70e10c" />


****

# rsyslog

## New drop in file configuration
<br>
In order to drop in a file (in log01), I went into the /etc/rsyslog.d directory and used wget to bring in a file from a specific github
<br>

```
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
```

<br>
This creates a file with all the contents from that webpage, rather than me typing it all in manually

# VYOS

## Password Change
<br>
In order to change the password, I opened conf and typed this command
<br>


```
set system login user <username> authentication plaintext-password <new_password>
```


## Logging authpriv messages
<br>
I adjusted the VyOS config to send authentication messages from fw1 to log01. In order to do that, I opened conf in vyos and set this command
<br>


```
set system syslog remote 172.16.50.5 facility authpriv level info
```

