When Relaxation is processing a request, there are points where you can inject some of your own logic. These are done by assigning handlers to the framework in the form of pointers to functions.

## Authorization Method

Relaxation can call a method you provide to check if a user is authorized to perform the action they have requested. To set this up, call the "AuthorizationMethod" setter when initializing the framework.

	application.REST.setAuthorizationMethod( CheckAuth )

Relaxation will call the configured method with one positional argument that looks like the following.

	{
		"Bean":		"ProductService",
		"Method":	"getProductByID,
		"Path":		"/product/1/",
		"Pattern":	"/product/{ProductID}/",
		"Verb":		"GET"
	}

This argument structure allows you to build your permissions around beans and methods _or_ paths and verbs. 

Your authorization method must respond with a boolean to let Relaxation know if the user is authorized. If you return "false", then the user will get a response with status (403 Forbidden).