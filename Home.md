# Linux Server Setup
This setup guide will follow the readme closely, but will go into more detail in some areas. This setup will utilize &quot;screens&quot;, which are virtual Linux terminals.<br>
## 0) Preperation:
1. open a linux terminal<br>
2. run `apt install screen`<br>
3. run `apt install git`<br>
4. install python 3.XX if not present<br>
5. install pip if not present<br>
## 1) Mounting realdebrid:
Please keep in mind that most debrid services dont allow you to access their service from multiple IP addresses in parallel. This is not an issue if you have a Plex server running, since everything you stream through plex (from any location, no matter how many in parallel) is routed through your servers IP address. While you have your plex server running though, you should not download from your debrid service in any other way than through plex.<br>
1. open a linux terminal<br>
2. run `wget https://github.com/itsToggle/rclone_RD/releases/download/v1.58.1-rd.2.2/rclone-linux`<br>
3. run `chmod u+x ./rclone-linux`<br>
4. run `./rclone-linux config`<br>
5. type n to create a new rclone remote<br>
6. type realdebrid to name your new remote &quot;realdebrid&quot;<br>
7. type 47 to choose the remote type &quot;47) realdebrid&quot;<br>
8. enter your realdebrid API key (https://real-debrid.com/apitoken)<br>
9. choose &quot;no&quot; when asked for advanced settings<br>
10. continue through the rest of the prompted instructions.<br>
11. type q to quit the rclone config menu.<br>
12. run `mkdir torrents` to create a directory named &quot;torrents&quot;<br>
13. run `screen -S rclone` to create a new virtual terminal named &quot;rclone&quot;<br>
14. press enter. You are now in the virtual terminal.<br>
15. run `./rclone-linux mount realdebrid: torrents --dir-cache-time 10s --allow-other`<br>
16. you should see the message &quot;The service rclone has been started&quot;<br>
17. press ctrl + a and then press d to exit out of the virtual terminal.<br>
18. run `ls torrents` to confirm that you can now see the 3 folders &quot;default&quot;, &quot;movies&quot; and &quot;shows&quot;. If you don't see anything or you get errors, run `screen -r rclone` to return to your virtual rclone terminal and investigate any errors.<br>
19. you have successfully mounted realdebrid. You can return to your virtual rclone terminal any time by running `screen -r rclone`.<br>
## 2) Setup Plex:
follow any number of online guides on how to install and start your Plex server. Once the server is running and you have claimed it with your Plex account, follow these steps:<br>
1. open a linux terminal<br>
2. run `chown -R plex:plex torrents`<br>
3. open the Plex webUI<br>
4. create a new Plex library for movies, add the folders &quot;/torrents/default&quot; and &quot;/torrents/movies&quot;<br>
5. create a new Plex library for shows, add the folders &quot;/torrents/default&quot; and &quot;/torrents/shows&quot;<br>
6. Recommendation: disable 'video preview thumbnails', disable the scheduled task 'perfom extensive media analysis' to reduce the download traffic<br>
7. Disable the libary setting &quot;Empty trash after every scan&quot;, to make sure that no content is removed accidentaly<br>
## 3) Setup plex_debrid:
1. open a linux terminal<br>
2. run git clone `https://github.com/chrishudson918/plex_debrid`<br>
3. run `pip install -r ./plex_debrid/requirements.txt`<br>
4. run `screen -S plex_debrid` to create a new virtual terminal named &quot;plex_debrid&quot;<br>
5. press enter. You are now in the virtual terminal.<br>
6. run `python3 ./plex_debrid/main.py`<br>
7. follow the setup instructions<br>
8. choose option &quot;1) Run&quot; to run the download automation<br>
9. press ctrl + a and then press d to exit out of the virtual terminal. You can return to the terminal any time by running screen -r plex_debrid<br>
<br>
