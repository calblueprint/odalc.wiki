# Current Deployment

The project is currently running on Heroku. We use Amazon S3 for serving static files and user-uploaded files. For third-party services, we use Stripe for payments and the Gmail API to send emails. Some Heroku add-ons are also used, most importantly Postgres and the SSL add-on.

In addition to the live site (bridge.odalc.org), we have a dev instance and a staging instance also both running on Heroku.

Nothing special needs to be done when deploying to Heroku. Just follow the [[configuration|Configuration]] page and the project should be up and running on Heroku.