# Downloading & Installing Quick Router

This package is distributed as a [Composer](https://getcomposer.org/) package. To install the package, you'll need to have Composer installed. If you don't have it installed already, you can download it from [here](https://getcomposer.org/download/).

**Note:** This guide assumes that you already have PHP installed on your system, and accessible within your `PATH` variable.

## Step 1. Install Composer

**Note:** If you already have composer installed, you can skip to [Step 2](#step-2-initialize-your-composer-project).

### Windows
For Windows systems, there is an [installer wizard](https://getcomposer.org/download/#:~:text=Composer%20Latest%3A%20v2.3.3-,Windows%20Installer,-The%20installer%20%2D%20which) that will get you started.

### Linux / Unix
Composer has created an [install script](https://getcomposer.org/doc/faqs/how-to-install-composer-programmatically.md) that can be executed with PHP. This script will download, validate, and install the latest version of Composer for you.

1. Create a file that will house the script:
```bash
touch install-composer.sh
```
<br>

2. Open the script for editing (you can another editor besides `nano` if you want):
```bash
nano install-composer.sh
```
<br>

3. Paste the following contents into the file:

<details>
  <summary>For single-user installation / current directory installation:</summary>

```sh
#!/bin/sh

EXPECTED_CHECKSUM="$(php -r 'copy("https://composer.github.io/installer.sig", "php://stdout");')"
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
ACTUAL_CHECKSUM="$(php -r "echo hash_file('sha384', 'composer-setup.php');")"

if [ "$EXPECTED_CHECKSUM" != "$ACTUAL_CHECKSUM" ]
then
    >&2 echo 'ERROR: Invalid installer checksum'
    rm composer-setup.php
    exit 1
fi

php composer-setup.php --quiet
RESULT=$?
rm composer-setup.php
exit $RESULT
```

</details>


<details>
    <summary>For multi-user installation:</summary>

```sh
#!/bin/sh

EXPECTED_CHECKSUM="$(php -r 'copy("https://composer.github.io/installer.sig", "php://stdout");')"
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
ACTUAL_CHECKSUM="$(php -r "echo hash_file('sha384', 'composer-setup.php');")"

if [ "$EXPECTED_CHECKSUM" != "$ACTUAL_CHECKSUM" ]
then
    >&2 echo 'ERROR: Invalid installer checksum'
    rm composer-setup.php
    exit 1
fi

php composer-setup.php --quiet --install-dir=/usr/local/bin --filename=composer
RESULT=$?
rm composer-setup.php
exit $RESULT
```

</details><br>

4. Make the script file executable:
```bash
sudo chmod +x ./install-composer.sh
```
<br>

5. Run the script to install Composer (note: if you're doing a system-wide installation, you'll need to run the script as root):
```bash
./install-composer.sh
```


## Step 2. Initialize your Composer Project

**Note:** If you're adding quick router to an existing project, you can skip to [Step 3](#step-3-add-quick-router-to-your-project)

1. Create a folder that will be home to your project:
```bash
mkdir myProject
cd myProject
```
<br>

2. Use composer to initialize a new project:
```bash
composer init
```
After executing this command, Composer will ask you a few questions about your package (e.g. author, license type, project type, and dependencies).

After the command completes, you should have a `composer.json` file generated within your project's directory.


## Step 3. Add Quick Router to your Project
During the previous step, Composer asked you if your project had any dependencies. If you did not provide any, you'll need to execute the following command to add it:
```bash
composer require ooobii/quick-router
```

This will add Quick Router as a dependency to your new project. The files that Composer downloads are saved to the `vendor` folder in your new project's directory.

Once Quick Router has been added & downloaded, you can create an `index.php` file in the root of your project's folder, and add Composer's auto-load script into this file:
```php
<?php
//this will work with windows or with unix-based systems.
require_once __DIR__ . DIRECTORY_SEPARATOR . 'vendor' . DIRECTORY_SEPARATOR .  'autoload.php';

//to make things a bit easier to read, you can also use the following:
//require_once __DIR__ . '/vendor/autoload.php';
```

## Step 4. Setup the `.htaccess` File.
An `.htaccess` file is used by the Apache web server to apply rules & configurations to a particular folder, and sub-folders contained within it. This file is needed by QuickRouter so that all requests that are received are always redirected to the `index.php` file.

> **Note:** Quick Router depends on the `mod_rewrite` Apache module in order fo function properly. Not having it enabled, or not writing this `.htaccess` file will cause Quick Router to not function properly.

Quick Router contains a helper class that allows you to quickly create a new `.htaccess` file with all of the required rewrite rules:

1. Add the following code to your `index.php` file:
```php
<?php
//this will work with windows or with unix-based systems.
require_once __DIR__ . DIRECTORY_SEPARATOR . 'vendor' . DIRECTORY_SEPARATOR .  'autoload.php';

//make a call to the helper method that will generate our .htaccess file.
\ooobii\QuickRouter\Helpers\SetupHtaccess::createHtaccessFile();
```

This will automatically create an `.htaccess` file with the configuration required by Quick Router. If you have any additional rules you need to specify, be sure to include them _above_ the comment signifying QuickRouter's configuration.

2. Run the `index.php` file to generate the `.htaccess` file.
```bash
php index.php
```

You should see an `.htaccess` file appear in your project's directory (the same folder where `index.php` is located).


### Conclusion
By following this guide, you have:
  - Setup your project's folder & initialized it as a Composer project.
  - Specified `ooobii/quick-router` as a dependency within your project.
  - Used Quick Router's helper method to generate the `.htaccess` file, so all incoming requests to your web server will be directed to the `index.php` file.

Now you can start declaring `\ooobii\QuickRouter\Router\Router` objects, and adding routes to them! See the [Create your First Router](./create-first-router) page for more information.