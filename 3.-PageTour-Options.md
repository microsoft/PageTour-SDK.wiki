
When we initialize PageTour we can send below configuration object of type PageTourOptions.

    interface PageTourOptions {
      tokenProvider?: TokenProviderOptions
      userInfo?: UserInfoOptions
      theme?: PageTourTheme
      tourStartDelayInMs?: number
      appInfo?: Map<string, string>
      navigator?: NavigatorOptions
      userActionProvider?: UserActionProvider
    }


`tokenProvider` - Token provider option set the authorization token for the api calls.  For example if you are using HttpRepository can you want to call your endpoint which requires auth token you need to implement `acquiretoken` and then Pagetour will automatically use that token for all the api calls.
Example to implement `acquiretoken`

    PageTour.init(this.repository, {  
    	 tokenProvider: {
    	   acquireToken: () => {
    	     return new Promise((resolve, reject) => {
    	       resolve(<<auth token>>);
    	     });
    	   }
    	 }
    });

`userInfo` - userInfo has 2 methods getCurrentUser() and getCurrentUserPermissions().
		`getCurrentUser()` -  Return the current user name which can be used in saving tour author name,  user actions etc. 
		`getCurrentUserPermissions()` - Returns the current user persimission. Valid values - 'get', 'list', 'update', 'create', 'import', 'export', 'delete' or we can 'All' for complete admin capabilities.
	
    userInfo: {
    	interface  UserInfoOptions {
    		getCurrentUser: () =>  string //return the current user name
    		getCurrentUserPermissions: () =>  string[] // return current user permission. 
    	}
    }
`theme` - Theme can be used to customize the PageTour UI. We can set the primary color, secondary color and text color as per the webpage theme. 

    interface  PageTourTheme {
    	primaryColor: string
    	secondaryColor: string
    	textColor: string
    	navigationButtonColor: string
    	isRounded: boolean
    	borderRadius?: number
    	fontFamily?: string
    }

**Default values :** 

    theme: {
    	primaryColor:  '#0063b1',
    	secondaryColor:  '#fdfdfd',
    	textColor:  '#252423',
    	navigationButtonColor:  '#0063b1',
    	isRounded:  false,
    	borderRadius: '10px'
    	fontFamily: 'Segoe UI'
    }

`tourStartDelayInMs` - It will delay the tours by certain milliseconds. It can be used in scenario where UI takes time to load. So users can set the values are per the choice. The default value is `1000 ms`.

`appInfo` - AppInfo is a map of key value pair which will be saved/associated with each tour. Suppose we want to pass AppName, AppId, TenantId we can pass that information using appInfo. This can be useful if we want to have single API to save all the tours for multiple applications.

`userActionProvider` - This interface can be used to record all the user actions. 

    interface  UserActionProvider {
	    recordUserAction: (tutorial: any, userAction: string, step: string, operation: string) =>  Promise<UserActions>
    }

