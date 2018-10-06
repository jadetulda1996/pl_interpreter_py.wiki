Issue : 
   When starting the python server, console will show something like "You have 14 unapplied migration(s)...".

Resolution:
   Open a console window, go to manage.py file location and run this command "python manage.py migrate"


Issue : PULL and PUSH issue with proxy settings

Resolution : 
    run command : git config --global http.proxy 172.31.11.250:8080
    run command : git config --global https.proxy 172.31.11.250:8080
    
    to remove:
       git config --global --unset http.proxy
       git config --global --unset https.proxy
Note: use HTTPS github url during pull/push when proxy is set and ssh was used during clone.