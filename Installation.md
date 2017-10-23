This is a quick guide on how to install the latest, greatest changes to luggage_blog found on the development branch.

Note: this does not apply to installations using luggage_blog's master branch.

Prerequisites (before install)
1. Have both [luggage_blog](https://github.com/isubit/luggage_blog) and [luggage_aliases](https://github.com/isubit/luggage_aliases) cloned on your site
1. Checkout the development branch for both of those repositories on your site
1. Install the icon and fontawesome modules

Installation
1. Run `drush en luggage_aliases -y; drush en luggage_blog -y`. If you install in that order instead of at the same time, you probably won't get weird field errors.
2. Run `drush fra -y` to make sure permissions are set.
3. If your site already has content, re-save all the people nodes. This will populate your list of blog authors.

Now you should be able to start blogging.