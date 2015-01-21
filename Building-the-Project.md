# Building the Project

This is for setting the project up locally.

## Step 1
Clone the repo:
```bash
git clone git@github.com:calblueprint/odalc.git
```

## Step 2
Make sure you have PostgreSQL set up on your machine (other backends can be fine, but the project is currently configured for PSQL). Then, create a PSQL user `odalc`:
```bash
createuser -U your_username odalc -d -r -P -h localhost
```

The password for this user should be `odalc` as well. Then, create a new database called `odalc_db`:
```bash
createdb -U odalc -E utf8 -O odalc odalc_db -h localhost
```

## Step 3
All Python dependencies can be installed with:
```bash
pip install -r requirements.txt
```
Using virtualenv is super super recommended


We use Bower and django-bower for front-end package management. To install these dependencies, run:
```bash
python manage.py bower_install
```

## Step 4

We also use grunt to automate tasks - for now, it's used specifically for compiling SASS and Javascript files, but we can look into using it more generally for our entire project. To set grunt up (it requires Node.js versions >= 0.8.0):
```bash
npm install -g grunt-cli
```

Change to the project root directory, then install the project's dependencies in `package.json` by running `npm install`.
Run `grunt` to begin watching files.

All SASS files are all imported into a `main.scss` which is compiled into a single `main.css`
