# Required Tools
* Lime Survey (or equivalent survey tool)
* Piwik Analytics 3.2 (or better)
* My SQL data base
* PHP 7.1 or newer
* Bootstrap 3.3.7
* PHP Mailer 5.2.22

# Installation Process of the SQT
## Step 1 | Configure the Online Survey
In our example the online survey will be created with the free tool [Lime Survey](https://www.limesurvey.org/de/). In the documentation section of this tool there are a lot of hints how to set up an online survey. To get an easy integration for the analytic tool Piwik it is essential to include the open source add on from [Steven Cohen](https://github.com/SteveCohen/Piwik-for-Limesurvey) to the Lime Survey Plugin-Manager. Furthermore the plugin should be configured as seen below:

![](https://github.com/bigisoftStefan/SQT/blob/master/Plugin_setting.jpeg)

## Step 2 | Installation of Piwik
After the online survey was successfully installed via Lime Survey, the next step is to install Piwik. The analytic tool can be downloaded for free from this [page](https://piwik.org). It is recommended to use the self hosting solution and the sub directory for the installation should be /analytic.

## Step 3 | Define the Events for Tracking by Piwik
Now it is time to define in the generated Lime Survey files, which events should be tracked by Piwik to enable a further analysis of this data. The files which should be manipulated can be find in the directory of the online survey (name_of_the_onlineSurvey/templates/default/views). In this sub directory a lot of .pstl files can be found. All files which were described below will need an update all other files stay the same.

### Surveylist.pstl
Add the following code at the bottom of the file:
```javascript
<script>
	// Sets a new user ID when opeining the online survey
	var uniqid = Date.now();
	_paq.push(['setUserId', uniqid + ""]);
</script>
```
### Navigator.pstl
Add the following code at the bottom of the file:
```javascript
<script>
	
	// Getting all radio buttons and their value for futher analysis
	function check_radios()
	{
		var radios = document.getElementsByClassName("radio");
		var answers = "";
		
		for( i = 0; i < radios.length; i++ ) 
		{
        	    if( radios[i].checked ) 
		    {
            	        answers = answers + radios[i].value + ";";
        	    }
    	        }
    	
    	       return answers;
        }
    
        function check_list()
        {
	 	var lists = document.getElementsByTagName("select");	 	
	 	var answer = lists[0].value + ";";
		
	 	return answer;
	}
	
	function check_text()
	{
		var elements = $('input:text');
		var answers = elements[0].value;
		
		return answers;
	}
	
	function check_textarea()
	{
		var text_area = document.getElementsByTagName("textarea");
		var answer = text_area[0].value;
		
		return answer;
	}
	
		
	_paq.push(['trackPageView']);
	// Save the answers in piwik as an event
	$("#movenextbtn").on("click",function() {
		if(document.getElementsByClassName("radio").length > 0)
		{
			_paq.push(['trackEvent', 'Answering', document.getElementsByTagName('p')[0].innerHTML, 
                        check_radios()]);
		}
		else if(document.getElementsByTagName("select").length > 0)
		{
			_paq.push(['trackEvent', 'Answering', document.getElementsByTagName('p')[0].innerHTML, 
                        check_list()]);
		}
		else if(document.getElementsByTagName("textarea").length > 0)
		{
			_paq.push(['trackEvent', 'Answering', document.getElementsByTagName('p')[0].innerHTML, 
                        check_textarea()]);	
		}
		else if($('input:text').length > 0)
		{
			_paq.push(['trackEvent', 'Answering', document.getElementsByTagName('p')[0].innerHTML, 
                        check_text()]);
		}
		
	});
		
	// Submits the answers to lime survey and therefore completes the survey
	$("#movesubmitbtn").on("click",function() {
		_paq.push(['trackEvent', 'Answering', document.getElementsByTagName('p')[0].innerHTML, check_textarea()]);
		_paq.push(['trackEvent', 'Survey Completion', 'Complete', 'TRUE']);
	});
	
	// Completed is false
	$("#clearallbtnlink").on("click",function() {
		_paq.push(['trackEvent', 'Survey Completion', 'Complete', 'FALSE']);});	
	
</script>
```

## Step 4 | Setting up the MYSQL Database
Set up a mysql database and insert the schema of the tables which can be found [here](https://github.com/bigisoftStefan/SQT/blob/master/7368952db4.sql).

## Step 5 | Installing Bootstrap
The actual version of Bootstrap can be downloaded from [here](https://getbootstrap.com) and the css file from this repository should be copied into bootstrap/css/custom.css.

## Step 6 | Installing PHPMailer
PHP Mailer can be downloaded from [here](https://github.com/PHPMailer/PHPMailer) and there is also the installation process described.

## Step 7 | Copy all PHP Files on the Web Server
Copy all php files from the current repository on your web server.

## Step 8 | Creating the Config.php File
The config.php file must be created and the following variables must be defined:
```php
<?php
    define ( 'MYSQL_HOST',      'xxx');
    define ( 'MYSQL_BENUTZER',  'xxx');
    define ( 'MYSQL_KENNWORT',  'xxx');
    define ( 'MYSQL_DATENBANK', 'xxx');
    define ( 'SMTP_HOST',	'xxx');
    define ( 'SMTP_USER',	'xxx');
    define ( 'SMTP_PWD',	'xxx');
    define ( 'PWD_CHAR', 	'xxx');
?>
```

## Step 9 | Final Source Tree
As an overview the final source tree must look like this:
/PHPMailer
/JScript
/bootstrap
/analytic
All PHP Files