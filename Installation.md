# Required Tools
* Lime Survey (or equivalent survey tool)
* Piwik Analytics 3.2 (or better)
* My SQL data base
* PHP 7.1 or newer
* Bootstrap
* PHP Mailer

# Installation Process of the SQT
## Step 1 | Configure the Online Survey
In our example the online survey will be created with the free tool [Lime Survey](https://www.limesurvey.org/de/). In the documentation section of this tool there are a lot of hints how to set up an online survey. To get an easy integration for the analytic tool Piwik it is essential to include the open source add on from [Steven Cohen](https://github.com/SteveCohen/Piwik-for-Limesurvey) to the Lime Survey Plugin-Manager. Furthermore the plugin should be configured as seen below:

![](https://github.com/bigisoftStefan/SQT/blob/master/Plugin_setting.jpeg)

## Step 2 | Installation of Piwik
After the online survey was successfully installed via Lime Survey, the next step is to install Piwik. The analytic tool can be downloaded for free from this [page](https://piwik.org). It is recommended to use the self hosting solution and the sub directory for the installation should be /analytic.