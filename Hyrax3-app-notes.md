## Install rvm, ruby and ror in Arch linux

### Install  rvm

Reference: https://wiki.archlinux.org/title/RVM

```
$ curl -L get.rvm.io > rvm-install
$ bash < ./rvm-install
```

You should lots of text and add lines to ~/.bashrc. You should see

> Thanks for installing RVM

Now, close out your current shell or terminal session and open a new one to set up your PATH and the rvm function.

```
$ type rvm | head -n
```

> rvm is hashed (/home/anusha/.rvm/bin/rvm)

Check if the rvm function is working:

```
$ rvm notes
```

This will produce an output similar to after installing rvm

```
$ rvm requirements 
```

> Checking requirements for manjaro. 
> Requirements installation successful.

Follow the returned instructions if any.

**Very important**: whenever you upgrade RVM in the future, you should always run *rvm notes* and *rvm requirements* as this is usually where you will find details on any major changes and/or additional requirements **to ensure your installation stays working**.

You may put in your `~/.bashrc` the following lines to get some useful features:

```
# RVM bash completion
[[ -r "$HOME/.rvm/scripts/completion" ]] && source "$HOME/.rvm/scripts/completion"
```

Also, make sure this exists in your ~/.bashrc file, so we can run rvm commands

```
[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" 
```

### Install Ruby

To see what Ruby environments are available to install, run:

```
$ rvm list known
```

To install Ruby 2.7.5

```
$ rvm install 2.7.5
```

> Install of ruby-2.7.5 - #complete  
> Ruby was built without documentation, to build it run: rvm docs generate-ri

Set Ruby 2.7.5 as the default ruby version

```
rvm use 2.7.5 --default
```

Install the docs

```
rvm docs generate-ri
```

Check the ruby version in use

```
$ rvm list
```

> =* ruby-2.7.5 [ x86_64 ]
> \# => - current
> \# =* - current && default
> \#  * - default

```
$ ruby --version
```

> ruby 2.7.5p203 (2021-11-24 revision f69aeb8314) [x86_64-linux]

#### Create a gemset

Create a gemset for Hyrax 3

```
rvm gemset create hyrax3
rvm gemset list
rvm gemset use hyrax3
```

To see the name of the current gemset 

```
 rvm gemset name
```

### Install rails 5.2.6

[Hyrax 3](https://github.com/samvera/hyrax/blob/main/documentation/developing-your-hyrax-based-app.md#rails) works with the [latest rails 5.2 version](https://rubyonrails.org/category/releases) (5.2.6)

```
gem install rails -v 5.2.6
```

> Done installing documentation for ...
> 36 gems installed

### Extras

#### Updating RVM

To upgrade to the most recent release version:

```
$ rvm get latest
```

Upgrading to the latest repository source version (the most bugfixes):

```
$ rvm get head
```

Remember to use rvmsudo for multi-user setups. Update often!

#### Uninstalling RVM

Executing

```
$ rvm implode
```

#### To delete a gemset

```
$ rvm gemset use <gemset_name>
$ rvm gemset delete <gemset_name>

```

#### To empty a gemset 

Remove all gems installed in the gemset

```
$ rvm gemset use <gemset_name>
$ rvm gemset empty <gemset_name>
```

## Create a Hyrax 3 based app

Create a Hyrax 3 based app called *hyrax3_app*

```
$ rails _5.2.6_ new hyrax3_app -m https://raw.githubusercontent.com/samvera/hyrax/v3.3.0/template.rb
```

Initialise git for *hyrax3_app*

```
$ cd hyrax3_app
$ git init
```

### Configuring the application

The many configuration options for Hyrax is available at *hyrax/config/initializers/hyrax.rb*

#### Enable citations

The options has been set to enable a link to the citations page for a work

```
config.citations = true
```

#### Use NOIDs for IDs

Hyrax uses NOIDs for files and collections instead of Fedora UUIDs

NOID is a 10-character string and UUID is a 32-character string with hyphens

The system has been configured to use NOIDs

```
config.enable_noids = true
```

#### File upload size

The default options are

```
config.uploader = {
  limitConcurrentUploads: 6,
  maxNumberOfFiles: 100,
  maxFileSize: 500.megabytes
}
```

#### Share your work button for public users

Should a button with "Share my work" show on the front page to all users (even those not logged in)? 

This has been set to not show the button to public users.

```
config.display_share_button_when_not_logged_in = false
```

#### Display schema.org metadata

Should schema.org microdata be displayed? 

schema.org microdata will be displayed on the work pages

```
config.display_microdata = true
```

#### Default date format

### Generate a work type

Using Hyrax requires generating at least one type of  repository object, or "work type." 

Use the hyrax work generator to create one or more work ypes, using CamelCase

```
rails generate hyrax:work Dataset
```

### Creating admin users

Ref: https://github.com/samvera/hyrax/wiki/Making-Admin-Users-in-Hyrax

This needs the gem [hydra-role-management](https://github.com/projecthydra/hydra-role-management#installing) added to the [Gemfile](https://github.com/CottageLabs/hyrax3_app/blob/master/hyrax/Gemfile#L82) and installed 

* Install the gem

  ```
  bundle install
  ```

* Generate the roles

  ```
  rails generate roles
  rails db:migrate
  ```

* Add an initial admin user via command-line

  ```
  admin = Role.create(name: "admin")
  admin.users << User.find_by_user_key( "your_admin_users_email@fake.email.org" )
  admin.save
  ```

* Restart the application and login as the admin user






