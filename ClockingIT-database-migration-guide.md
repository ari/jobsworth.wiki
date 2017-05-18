This guide is intended to provide basic instructions for database migration process from ClockingIT 0.9.33 to the latest jobsworth version at master branch.

> There's also a new **[automatic script](https://github.com/frank-orellana/jobsworth-installer/tree/master/migration-from-hosted)** to migrate the data from hosted in the **[jobsworth-installer project](https://github.com/frank-orellana/jobsworth-installer)**. You can migrate the data directly to a new version of jobsworth installed in your system.

The guide gives only the idea of how to migrate so any additional information would be appreciated.

## Warnings

* Chats and forums have gone in jobsworth so you lose them after migration.
* You may also lose content of project_files table because some of the migration scripts need project files to reside in file system.

## Prerequisites

* Ubuntu 12.04 (it's better to do all the stuff in virtual machine because many Ruby versions and its dependencies may be used during migration).
* rvm, ruby 1.9.3, ruby 1.8.7 and other dependencies installed like described in [[Installation-of-jobsworth-v2.1-on-Ubuntu-12.04]].
* ClockingIT database dump obtained from "Preferences/Company Settings" page of hosted version.

## Migration process

The migration process consists of the following steps:
* step 1: Setup jobsworth
* step 2: Checkout jobsworth to 0.9.33 version (or around) and restore database from dump
* step 3: Iterate through commits (from 0.9.33 to master version) which were changed db/migration dir and apply migration scripts to the database. On each iteration you should setup jobsworth configs, correct ruby and gems dependencies for "rake db:migrate" run. The latter is the hardest part of the migration because of version mismatches between ruby dependencies (and because I am not ruby specialist at all :).
* step 4: Dump migrated database for further use on production environment.

### Commits iteration strategies

The core of migration process is commits iteration strategy. I tried different ones during migration:

* Iterate through release tags.

* Iterate till "rake db:migrate" gives migration error, then find migration script which gave the error, find the latest commit for the script and then checkout to the commit and rerun "rake db:migrate". Something like this:

at branch master:
<pre>
$ rake db:migrate
Run database migrations if required.
==  CopyTaskOwnerToWatcher: migrating =========================================
-- Copying task creators to watchers.
rake aborted!
An error has occurred, all later migrations canceled:

Mysql2::Error: Unknown column 'tasks.type' in 'where clause': SELECT `tasks`.* FROM `tasks`  WHERE (tasks.type != 'Template')
</pre>

find commits on which the migration added
<pre>
$ git grep CopyTaskOwnerToWatcher db/migrate
db/migrate/20081207130300_copy_task_owner_to_watcher.rb:class CopyTaskOwnerToWatcher &lt; ActiveRecord::Migration
</pre>

<pre>
$ git log --pretty=oneline db/migrate/20081207130300_copy_task_owner_to_watcher.rb
1a8e1a44b02937292291ac65067db3fb5c4ab994 fix 'Soon-to-be-deprecated ActiveRecord calls' codes : part 5
1d1e66400e127a1701c9724aafca5fda538b74e9 adding file perm changes
fa3087c1df9afc5358a65fa8e936e466d1792cbc Instead of owners being notified for every message added to a task, the owner is now added to the default list of people to notify. 
</pre>

switch to the last (newest) one
<pre>
$ git checkout fa3087c1df9afc5358a65fa8e936e466d1792cbc
</pre>

update environments

<pre>...</pre>

and rerun migrate

<pre>
$ rake db:migrate
</pre>

But these two strategies didn't lead me to success.

So I manually picked some commits from the set:
<pre>
$ git log bc80aca96e5591377d10a4555975507e5acee6f6.. --reverse --pretty=oneline db/migrate/
</pre>

* Iterate through "stable" db/migrate/ state commits

My internal criteria was to pick commits of stable db/migrate/ states (something after merges, end of feature implementation, etc.), so scripts in db/migrate/ have no changes in further history.

The final commit list which I used for successful migration is:
<pre>
bc80aca96e5591377d10a4555975507e5acee6f6
2a3bc2ad39a82a2c2723b54561f124d38133a475
705274bef308fb3acc2f419ba978800ccab95e8b
5bd73d4a0adf5ebe5d71540da0b8575114382fde
edd96e44532267c0967a4473ef38946e09f239b6
8396d923596ddb580431ca9529bf7d122a25f767
06f5df8d5eafd8512f28de8c377c8daa33ebf471
4adc8acec9302abd7bf3625dc652ed0f9f436a47
da85bb40d9b56a94b324b6ec08e6b48cc7ba1a48
master
</pre>


### Step 1: Setup jobsworth

#### 1.1. Run all commands as root

<pre>
$ sudo su
</pre>

#### 1.2. Get jobsworth sources

<pre>
$ git clone https://github.com/ari/jobsworth /usr/local/www/jobsworth
$ cd /usr/local/www/jobsworth
</pre>

#### 1.3. Use ruby 1.8.7

<pre>
$ ln -s /var/run/mysqld/mysqld.sock /tmp/mysql.sock
$ source /usr/local/rvm/scripts/rvm
$ export RAILS_ENV=production
$ rvm use 1.8.7
</pre>


### Step 2: Setup database

#### 2.1. Checkout a revision around the time ClockingIT and jobsworth starting deviating

<pre>
$ git checkout bc80aca96e5591377d10a4555975507e5acee6f6
</pre>

#### 2.2. Run setup.rb and follow the instructions

It will create all nesessary directories and database and may ask you to install some missing gems.
Since we need jobsworth here only for database migration the default database name, user and password may be used (dbname: cit, username: cit, password: cit)

<pre>
$ ./setup.rb
</pre>

#### 2.3. In case of fail creating database and schema on step 2.2 do it by hand:

<pre>
$ echo "CREATE DATABASE cit DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci; GRANT ALL ON cit.* TO 'cit'@'localhost' IDENTIFIED BY 'cit'; FLUSH PRIVILEGES;" | mysql -u root -p
$ rake db:schema:load
$ rake db:migrate
</pre>

#### 2.4. Apply database dump

Now you have database named cit without any data. You'll need now to import ClockingIT backup into the database.
But ClockingIT schema differs from schema given at bc80ac commit (I didn't find the right one), so edit backup dump by hand before restoring it.
The difference is in number of columns of "companies" table: jobsworth@bc80ac hasn't the last column in the table.

Create backup of backup:

<pre>
$ cp ClockingIT-backup.sql ~/ClockingIT-backup2.sql
</pre>

and edit ClockingIT-backup2.sql to achieve something like this:

<pre>
- INSERT INTO `companies` VALUES ('69706','company','admmin@company.com','admin','2010-02-17 09:04:21.260945','2010-02-17 09:04:21.260945','company','1','1','1','1','0','2012-10-08 10:18:21.907188');

+ INSERT INTO `companies` VALUES ('69706','company','admmin@company.com','admin','2010-02-17 09:04:21.260945','2010-02-17 09:04:21.260945','company','1','1','1','1','0');
</pre>

Apply the patched backup

<pre>
$ mysql -p -u cit cit &lt; ~/ClockingIT-backup2.sql
</pre>

If you still experience problems with columns mismatch then discover error table columns in mysql shell using "DESCRIBE table_name;" command and compare number of columns with ClockingIT-backup2.sql. Then "DROP DATABASE cit", edit the dump and go back to 2.3 step.


###  Step 3: Migrate database
 
Unfortunately I can't provide you with exact commands of environment setup during commits iteration especially for old commits because it heavily depends on your environment. But the main idea is to look into RELEASE NOTES, README and setup.rb, switch to correct ruby version, setup/update ruby gems, recreate configs in config/ dir (setup.rb would do that for you), and then run "rake db:migrate". 
 
#### 3.1. 

<pre>
$ git checkout 2a3bc2ad39a82a2c2723b54561f124d38133a475
</pre> 
Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

Update gems (note "rvm use 1.8.7" at 1.3 step)

<pre>
$ gem update
</pre>

Run migration process

<pre>
$ rake db:migrate
</pre>

#### 3.2.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout 705274bef308fb3acc2f419ba978800ccab95e8b
</pre>

Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

Update gems

<pre>
$ gem update
</pre>

Run migration process

<pre>
$ rake db:migrate
</pre>

#### 3.3.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout 5bd73d4a0adf5ebe5d71540da0b8575114382fde
</pre>

Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

Update gems

<pre>
$ gem update
$ gem install -v=2.3.12 rails
$ rake gems:install
</pre>

Run migration process (it was successful for me only for 2.3.12 rails version)

<pre>
$ RAILS_GEM_VERSION=2.3.12 rake db:migrate
</pre>

#### 3.4.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout edd96e44532267c0967a4473ef38946e09f239b6
</pre>

Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

Update gems

<pre>
$ rake gems:install
</pre>

Run migration process

<pre>
$ RAILS_GEM_VERSION=2.3.12 rake db:migrate
</pre>

#### 3.5.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout 8396d923596ddb580431ca9529bf7d122a25f767
</pre>

Switch to ruby 1.9.3

<pre>
$ rvm use 1.9.3
</pre>

Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

On this step I had problem running rake db:migrate. It was aborted with error:
"cannot load such file -- lib/localization"
So I commented out localization in config/environment.rb:

<pre>
#require File.join(File.dirname(__FILE__), '../lib/localization.rb')
#Localization.load
</pre>

and moved out localization rake files:

<pre>
$ mv lib/tasks/localization.rake lib/tasks/localization.rake.bak
$ mv lib/localization.rb -> lib/localization.rb.bak
</pre>

After that I installed some missing gems for ruby 1.9.3:

<pre>
$ gem install -v=2.3.12 rails
$ gem install -v=1.2.3 test-unit
$ gem install mysql
$ rake gems:install
</pre>

Run migration process

<pre>
$ RAILS_GEM_VERSION=2.3.12 rake db:migrate
</pre>

#### 3.6.

Revert all previous changes

<pre>
$ git checkout lib/tasks/localization.rake
$ git checkout lib/localization.rb
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout 06f5df8d5eafd8512f28de8c377c8daa33ebf471
</pre>

Run setup.rb and follow instructions. DON'T initialize database schema, so say "n" on "Initialize database schema [n]: ".

<pre>
$ ./setup.rb
</pre>

I had dependencies problems on this step with ffi 1.0.6 and RedCloth 4.2.7. So I patched Gemfile.lock:
<pre>
--- a/Gemfile.lock
+++ b/Gemfile.lock
@@ -1,7 +1,7 @@
 GEM
   remote: http://rubygems.org/
   specs:
-    RedCloth (4.2.7)
+    RedCloth (4.2.9)
     ZenTest (4.5.0)
     abstract (1.0.0)
     actionmailer (3.0.7)
@@ -51,7 +51,7 @@ GEM
       xpath (~> 0.1.2)
     celerity (0.8.9)
     childprocess (0.1.8)
-      ffi (~> 1.0.6)
+      ffi (>= 1.1.5)
     ci_reporter (1.6.4)
       builder (>= 2.1.2)
     configuration (1.2.0)
@@ -77,7 +77,7 @@ GEM
       abstract (>= 1.0.0)
     exception_notification_rails3 (1.2.0)
     faker (0.3.1)
-    ffi (1.0.7)
+    ffi (1.1.5)
       rake (>= 0.8.7)
     gchartrb (0.8)
     gherkin (2.3.7)
</pre>
     
Update gems:

<pre>
$ bundle install
</pre>

Patch migration script:
<pre>
--- a/db/migrate/20100914011439_create_email_addresses.rb
+++ b/db/migrate/20100914011439_create_email_addresses.rb
@@ -1,3 +1,5 @@
+require 'migration_helpers'
+
</pre>

Run migration process

<pre>
$ rake db:migrate
</pre>

#### 3.7.

Revert all previous changes

<pre>
$ git checkout Gemfile.lock
$ git checkout db/migrate/20100914011439_create_email_addresses.rb
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout 4adc8acec9302abd7bf3625dc652ed0f9f436a47
</pre>

Run migration process

<pre>
$ ./update.sh
</pre>

#### 3.8.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to next commit

<pre>
$ git checkout da85bb40d9b56a94b324b6ec08e6b48cc7ba1a48
</pre>

Run migration process

<pre>
$ ./update.sh
</pre>

#### 3.9.

Revert db/schema.rb from previous session

<pre>
$ git checkout db/schema.rb
</pre>

Checkout to master branch

<pre>
$ git checkout master
</pre>

Run migration process

<pre>
$ ./update.sh
</pre>

###  Step 4: Dump migrated database

<pre>
$ mysqldump --skip-triggers --compact --no-create-info -c cit > ~./jobsworth-dump.sql
</pre>

And you're done :)