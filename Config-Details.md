When you create an instance of Relaxation, the constructor takes an argument of "Config".

	var Relaxation = new com.Relaxation.Relaxation( "./RestConfig.json.cfm" );
	Relaxation.setBeanFactory( application.BeanFactory );

The Config argument is of type "any". You may supply your config any of the following.
* Relative path to a JSON config file
* Absolute path to a JSON config file
* String of JSON
* ColdFusion Structure

# "RequestPatterns"

Currently, the only key in the config object is "RequestPatterns". This is where you define the URI patterns your API will handle.

Each URI handler is defined as follows:

* **{URI Pattern}** (e.g. "/product/{ProductID}")
    * **{Verb}** (e.g. GET)
        * **Bean** (e.g. "ProductService")
        * **Method** (e.g. "getProductByID")
        * **DefaultArguments** (Optional)
            * Arg1 (e.g. "Deleted": false)
            * Arg2 (e.g. "Available": true)
            * ...

## URI Pattern

The key names in the "RequestPatterns" object are URI patterns (e.g. "/product/{ProductID}"). When building URI patterns, you may use tokens surrounded by {}s.

For example: An HTTP client makes a GET request for "/rest/product/123" to your server. It is matched to the request pattern "/product/{ProductID}". Your method will receive a "ProductID" argument with the value "123".

### Verb

Each URI pattern contains an object that has keys for the HTTP verbs it will support (e.g. GET, POST). Each verb contains and object with 2 required keys ("Bean", and "Method") and 1 optional key ("DefaultArguments").

**Bean** is the value that will be passed to `getBean(Bean)`.
**Method** is the method that will be called on the "Bean". 
**DefaultArguments** will be used as defaults for the argument collection that will be provided when your method is called.

# Example Config

	{
		"RequestPatterns": {
			"/product": {
				"GET": {
					"Bean": "ProductService"
					,"Method": "getAllProducts"
				}
				,"POST": {
					"Bean": "ProductService"
					,"Method": "addProduct"
				}
			}
			,"/product/all-active": {
				"GET": {
					"Bean": "ProductService"
					,"Method": "getAllProducts"
					,"DefaultArguments": {
						"Active": 1
						,"Status": "Available"
					}
				}
			}
			,"/product/colors": {
				"GET": {
					"Bean": "ProductService"
					,"Method": "getProductColors"
				}
			}
			,"/product/{ProductID}": {
				"GET": {
					"Bean": "ProductService"
					,"Method": "getProductByID"
				}
				,"PUT": {
					"Bean": "ProductService"
					,"Method": "saveProduct"
				}
			}
			,"/product/{ProductID}/colors": {
				"GET": {
					"Bean": "ProductService"
					,"Method": "getProductColorsByProduct"
				}
			}
		}
	}