## Quickly setup PageTour SDK in your project and try out its features

## Installation


### PageTour SDK

    npm install pagetour-sdk

### Repository package
To quickly try out PageTour, use LocalStorageRepository. It uses browser local storage to store and retrieve the tours.

`npm install pagetour-sdk.local`

> Note: This package only persists the data in browser local storage. It is meant for only trying out the sdk. To use the sdk in your app, use the HttpRepository package 



## Usage
### Import the library

    import { PageTour } from 'pagetour-sdk';
    ...
    const options = {};
    
### Import and initialize the repository or implement the IPageTourRepository interface
1. LocalStorageRepository

	    import { LocalStorageRepository } from 'pagetour-sdk.local';
	    ...
	    this.repository = new LocalStorageRespository();
	    
2. HttpRepository

	    import { HttpRepository } from 'pagetour-sdk.http';
	    ...
	    /** 
	    HttpRepository takes a configuration object containing 
	    baseUrl of the API to be called for storing and retrieving tours.
	    Additionlly getEndpoint, putEndpoint, postEndpoint and deleteEnedpoints
	    can be provided. 
	    */
	    import { HttpRepository } from 'pagetour-sdk.http';
	    ...
	    this.repository = new HttpRepository({baseUr:'https://api-baseUrl.com/'});
	
3. Implement the interface: Refer to the docs for implementing the interface.	    

### Initialize PageTour and get its instance

    Pagetour.init(this.repository, options);
    this.pagetour = PageTour.GetInstance();
### Install and import bootstrap
Pagetour uses bootstrap. Import it in the global stylesheet.

    '@import '~bootstrap/dist/css/bootstrap.css';

### Import css in the global stylesheet

    @import '~pagetour-sdk/dist/css/pagetour.css';

### Open PageTour manager on button click

    const OpenManagerButton = document.getElementById('manage-tours');
    OpenManagerButton.onClick = Pagetour.GetInstance().openPageTourManageDialog();

## Sample App
Location: 
1. Clone the repo
2. got to PageTour-SDK/sample run `npm install` and then `npm run start`
3. Browse to http://localhost:4200