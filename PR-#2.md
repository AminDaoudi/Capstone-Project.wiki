## Progress Report #2

This week we hahve down the following: 

1. Send an Email through Kali Linux
2. Formatted an email through python to look professional and real
3. Included a "phishing" link in our email (just a blank link) 

**Sending an Email Through Kali:**

We did this through pythons smtplib library. This approach connects directly to Gmail’s SMTP server to send the email, which is simpler and doesn’t require configuring Postfix or other mail server software.

We need to generate a Gmail App Password 

We did this in through our gmail account project gmail account by browsing to here: 

https://myaccount.google.com/apppasswords

Once in there we created an app password key that gave us a 16 digit password that we can now use in our script. 

Below is our python script we created to send a basic email from our companys gmail to my champlain.edu email: 

```
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Gmail account credentials
sender_email = "guardphish@gmail.com"
receiver_email = "adie.stevens@mymail.champlain.edu"
password = "xxxx xxxx xxxx xxxx"  # App Passowrd here - 2FA MUST BE TURNED ON

# Create the email content
subject = "Test Email from Kali"
body = "Hello, this is a test email sent from my Kali Linux machine."

# Set up the MIME
message = MIMEMultipart()
message["From"] = sender_email
message["To"] = receiver_email
message["Subject"] = subject
message.attach(MIMEText(body, "plain"))

# Connect to Gmail’s SMTP server and send the email
try:
    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.starttls()  # Upgrade the connection to a secure TLS connection
        server.login(sender_email, password)
        server.sendmail(sender_email, receiver_email, message.as_string())
    print("Email sent successfully!")
except Exception as e:
    print(f"Error: {e}")

```

Then executed: 

```
Python3 send_email.py
```

Then it showed up in my champlain.edu inbox as follows:

<img width="617" alt="image" src="https://github.com/user-attachments/assets/c29f59c6-fd5e-48f0-8d89-e2df593ab630">

This is a good start, however, it is not put that well together. We want something that looks more professional. 

**Formating and including link in email with python:**

We went back into our script and modifed it to use HTML format. 

```
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Gmail account credentials
sender_email = "guard.phish@gmail.com"
receiver_email = "adie.stevens@mymail.champlain.edu"
password = "uxbt bcrn mnlj kubf"  # Replace with your 16-character app password

# Create the email content
subject = "Urgent Message from LinkedIn"
link = "https://example.com/reply"  # Replace this with the actual link

# Use HTML to format the message with line breaks and a clickable link
body = f"""\
Good Afternoon,<br><br>
This is Adie from the IT Security Team. Ricky Bobby sent you an urgent message via LinkedIn. Click the link below to reply:<br><br>
<a href="{link}">{link}</a><br><br>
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

This gave the email a lot more options to make it look more professional and not just a simple body messsage. In here we were able to add a link which would in the future be our phishing link. Here is what it looked like on the end users side:

<img width="563" alt="image" src="https://github.com/user-attachments/assets/9531a301-4398-40b4-a29c-a5cc2e6452a4">

**Overview & Next Steps:**

We got a good understanding on how to format an email through html and how to send it through kali. Our next steps are going to involve: 

1. Creating an internal web server
2. Get feedback of who has visited that server so we know who has been phished
2. How to automate this email task


