# Exercise 1 - Security

- ``git clone git@github.com:yukideluxe/catbook.git``
- ``bundle``
- ``rake db:setup``
- ``rake bower:install``
- ``rails server``
- Use rails console to make a cat non visible 
  - ``rails console``
  - ``Cat.find(1).update_attribute(:visible, false)``
- Try to access the cat profile ``/cats/1`` and see that you get a 404
- Read the documentation and spot the security issues of the app
  - Hint: one will be trying to access the hidden cat profile!
- Fix them!