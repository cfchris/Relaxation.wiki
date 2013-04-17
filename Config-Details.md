When you create an instance of Relaxation, the constructor takes an argument of "Config". See example.

	var Relaxation = new com.Relaxation.Relaxation( "./RestConfig.json.cfm" );
	Relaxation.setBeanFactory( application.BeanFactory );

The Config argument is of type "any". You may supply your config as one of the following.
* Relative path to a JSON config file
* Absolute path to a JSON config file
* String of JSON
* ColdFusion Structure
 