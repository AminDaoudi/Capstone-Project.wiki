## Progress Report #4 

For this progress report we wanted to combine our newly created webserver within our phishing email. We are going to disguise the server into a link then include that link in our python script that sends out an email to a specific user. Plus we are going to clean up our visitor log a little bit to just display IP addresses. 

**New Python Script**

We want to go back into our python script and edit it to include our phishing link. Along with that we want to disguise our link so it does not look like it is just going to some random local web server but actually going to a appropriate website in the context of the phishing email. 

Here is our newly modified script below: 

```
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Gmail account credentials
sender_email = "guard.phish@gmail.com"
receiver_email = "adie.stevens@mymail.champlain.edu"
password = "uxbt bcrn mnlj kubf"  # Replace with your 16-character app password

# Web server tracking link
tracking_link = "http://10.0.17.5:5000"

# Create the email content
subject = "Urgent Message from LinkedIn"
disguised_link = f"https://www.linkedin.com/in/ricky-bobby"  # This is what the recipient sees

# Use HTML to format the message with line breaks and a clickable disguised link
body = f"""  
Good Afternoon,<br><br>
This is Adie from the IT Security Team. Ricky Bobby sent you an urgent message via LinkedIn. Click the link below to reply:<br><br>
<a href="{tracking_link}">{disguised_link}</a><br><br>
Thanks,<br>
Adie
"""

# Set up the MIME
message = MIMEMultipart("alternative")
message["From"] = sender_email
message["To"] = receiver_email
message["Subject"] = subject

# Attach the HTML version of the email
html_part = MIMEText(body, "html")
message.attach(html_part)

# Connect to Gmail’s SMTP server and send the email
try:
    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.starttls()  # Secure the connection
        server.login(sender_email, password)
        server.sendmail(sender_email, receiver_email, message.as_string())
    print("Email sent successfully!")
except Exception as e:
    print(f"Error: {e}")

```

Now when we send this out. On the reciever side it looks like this: 

![image](https://github.com/user-attachments/assets/44bf754e-904d-4485-b8c6-94b9c1244189)

When you click on this link it still brings you to that same local web server as before while tracking your IP

**Cleaning up Visitor Log**

Now our visitor log is still a little messy and we want to just see the IP's of those who have visited the site and nothing more. We edited our python script as the following: 

```
from flask import Flask, request

app = Flask(__name__)

@app.route("/")
def track_visit():
    # Get visitor information
    visitor_ip = request.remote_addr  # Get the visitor's IP address

    # Log only the IP address to the log file
    with open("visitor_log.txt", "a") as log_file:
        log_file.write(f"{visitor_ip}\n")

    # Display a message to the visitor
    return "This link has been tracked. Please contact IT if you didn't intend to visit this page."

if __name__ == "__main__":
    # Run the server on all interfaces, port 5000
    app.run(host="0.0.0.0", port=5000)

```
Now when we cat our visitor log it looks like the following: 

![image](https://github.com/user-attachments/assets/dd742eb2-da6e-40f6-bfd3-5ab8fb0f2ea6)

**Overview and Next Steps:**

Now we have a solid base understanding of what we want to do and how we want to go about it. I am assume we might use different tools or applications moving forward as testing continues but this gave us a solid start. So next we want to kind of implement this idea into a real domain. In order to stay we will need to set up the following for our next progress report: 

**Test Domain Setup** 
1. Domain Controller (Windows)
2. Mail Server (Ubuntu) - Perhaps hosted email server? 
3. Web Server (Ubuntu) 
4. Workstations 1 - 2 (Windows)
5. Logging Server? (Ubuntu) 