## Progress Report #3

Now for our next step we wanted to create some sort of web server that tracked which users visited it. The reason we are doing this is so that we can sneak this link into our phishing emails, that way when a end user clicks on this link they will be brought to this webpage. Then on the backend we will be able to track our has visited it. 

**Creating the Web Server**

We used Pythons Flask framework to create the web server that can log each visitor. Flask is really easy to set up and allows us to create endpoints that log information whenver someone accessees the link. 

```
#install flask 
pip install flask 
```

Here is what our application code looked like.

```
from flask import Flask, request
from datetime import datetime
import logging

app = Flask(__name__)

# Set up logging to track visitors
logging.basicConfig(filename="visitor_log.txt", level=logging.INFO)

@app.route("/")
def track_visit():
    # Get visitor information
    visitor_ip = request.remote_addr
    user_agent = request.headers.get("User-Agent")
    access_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    # Log visitor information
    logging.info(f"IP: {visitor_ip}, Time: {access_time}, User-Agent: {user_agent}")

    #Display a message to the visitor
    return "This link has been tracked. Please contact IT if you didn't intend to visit this page."

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

```
# Run the Flask Application
pyhton phishing_tracker.py
```

When a user goes to this webserver they will see this: 

![image](https://github.com/user-attachments/assets/f4d79ddf-429b-4eb3-987c-4e9ba749304b)

**Tracking**

Now after we get some traffic through and go to this internal web server from a couple different machines we can track the different IPs of those end users that visited this site, meaning they have been phished

```
#View machines that have visited the webserver
cat visitor_log.txt
```

![image](https://github.com/user-attachments/assets/56e31a75-3de5-4322-8615-73742da96051)

In here we can see the IP Address of machines that have visited this site. 

**Overview & Next Steps**

This gave us a good idea of how to track users who have visited a certain webserver. However, there are some additional steps to take to improve this that we will be focusing on in our next progress reports: 

1. How to include this link in an email and disguise it
2. Is it possible to get more than IP Address. Preferably we would like to be getting back just a gmail account. 
3. Clean up the visitor log so it is easier to look at
