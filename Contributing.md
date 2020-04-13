# How other people interested can help add new features

If anyone is interested in working with me on this app, please do you are heavily requested. Please read on.

## Dependencies
The app uses these dependencies and packages:

* Django
* Django Crispy Forms
* Django User Agents
* Pillow (Python Imaging Library)
* SQLite for database

Production Dependencies on PythonAnywhere:
* python-dotenv

The app is currently posted on Python Anywhere. They provide their own server and WSGI configs and also serve static files themselves which has made the production process easy. 

To get started, clone this repo and start a pull request. Make sure to use your preferred virtual environment manager and get the packages first, really important. Since the app is on source control, confidential credentials like the Django secret key and the Gmail account and password are stored in an environment variable on Python Anywhere. Please contact me regarding this and I will send the secret key. This app uses its own Google email and password that is solely used for this app. I don't see a reason what anyone could do with its email and password. But if anyone wants to modify the current Contact Me or reset password features please contact for the email and password.
The environment variables (if sent to you) must be stored as **DJANGO_SECRET_KEY**, **EMAIL_HOST_USER**, **EMAIL_HOST_PASSWORD**.

Thanks and I appreciate any help.