# Project Structure

`odalc/courses` - module for the `Course` and `CourseFeedback` models and their related views/forms.

`odalc/users` - module for the base `User` model and its subclasses for individual user types. Also includes forms/views
for authentication and mixins for permissions.

`odalc/lib` - module for interfaces with third-party services. This includes emails, Stripe, and Amazon S3.

`odalc/base` - module the views for the home page and other static pages, along with custom `manage.py` commands

`odalc/odalc_admin` - module for pages that ODALC admins interact with

`odalc/students` - module for pages that students interact with

`odalc/teachers` - module for pages that teachers interact with

`odalc/templates` and `odalc/static` is structured in the same way as above, so that templates and static files are namespaced and we won't have to worry about clashing names

