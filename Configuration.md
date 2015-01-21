# Configuration

## Environment Variables
There are several environment variables that need to be set for things to run properly. **When running the project locally, the only ones that need to be set are the AWS variables.**

```
# Heroku confs
BUILDPACK_URL               https://github.com/heroku/heroku-buildpack-python
PYTHONPATH                  /app


# Project confs
DJANGO_SECRET_KEY           <django secret key>
SITE_URL                    <domain of site>
# IS_PROD is set on staging and production servers
# IS_DEV is set on the dev server - don't set this when working on this locally
# These environment variables are only checked that they exist, so the actual
# value of these don't matter (i.e. setting them to 0 is still setting them to
# "true")
IS_PROD                     1
IS_DEV                      1
# These are for the initial admin user that is created when the project is
# deployed
INITIAL_ADMIN_EMAIL         <admin_user_email>
INITIAL_ADMIN_PASSWORD      <admin_user_password>
INITIAL_ADMIN_FIRST_NAME    <admin_user_first_name>
INITIAL_ADMIN_LAST_NAME     <admin_user_last_name>


# Amazon S3 confs
AWS_ACCESS_KEY_ID           <aws_access_key_id>
AWS_SECRET_ACCESS_KEY       <aws_secret_access_key>
S3_BUCKET                   <s3_bucket_name>


# Email confs - using Gmail to send emails
EMAIL_HOST                  smtp.gmail.com
EMAIL_HOST_PASSWORD         <gmail_password>
EMAIL_HOST_USER             <gmail_account>
EMAIL_PORT                  587
EMAIL_USE_TLS               1


# Stripe confs
STRIPE_PUBLIC_KEY           <stripe public key>
STRIPE_SECRET_KEY           <stripe secret key>
```

## Commands
If deploying/running for the first time, there are a few commands that need to be run to set up Django's migrations:
```bash
python manage.py migrate
python manage.py initialize
```

If you want seed data to work with, you can also run:
```bash
python manage.py seed_data
```
