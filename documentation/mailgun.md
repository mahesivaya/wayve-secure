API Key: <MAILGUN_API_KEY>
Sandbox Domain: sandboxcaafb9b3450740c7a2f193e6c9c7208e.mailgun.org
Base URL: https://api.mailgun.net

python sample 
import os
import requests
def send_simple_message():
  	return requests.post(
  		"https://api.mailgun.net/v3/sandboxcaafb9b3450740c7a2f193e6c9c7208e.mailgun.org/messages",
  		auth=("api", os.getenv('API_KEY', '<MAILGUN_API_KEY>')),
  		data={"from": "Mailgun Sandbox <postmaster@sandboxcaafb9b3450740c7a2f193e6c9c7208e.mailgun.org>",
			"to": "Mahesh <mahesh@fluxze.com>",
  			"subject": "Hello Mahesh",
  			"text": "Congratulations Mahesh, you just sent an email with Mailgun! You are truly awesome!"})