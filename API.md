**This document describes exposed APIs**

###### API for Scrapping new URL. 
###### URL: 
`/api/v1/scrapper.json`
###### Method: 
`POST`

###### Parameters:
Name | Type | Description | Remarks |
-----|------|-------------|---------|
url | String | url to the page for scrapping | Mandatory parameter |

###### Please Refer Sample Request and Response:

###### Sample Request
![scrapper-post-request](https://cloud.githubusercontent.com/assets/7837010/17436951/640a4648-5b38-11e6-8166-3c7f40625c86.png)

###### Sample Response
```json
{
	"http://www.botreetechnologies.com": {
		"h1": [
			"Canvas To Cloud"
		],
		"h2": [
			"Productize",
			"Complex Problem Solving"
		],
		"h3": [
			"Objective",
			"Approach"
		],
		"link": [
			"http://www.botreetechnologies.com/canvas-to-cloud",
			"http://www.botreetechnologies.com/mission"
		]
	}
}
```

###### API for get scrapped data. 
###### URL: 
`/api/v1/scrapper.json`
###### Method: 
`GET`

###### Parameters:
No Parameters Required.

###### Please Refer Sample Request and Response:

###### Sample Request
![scrapper-get-request](https://cloud.githubusercontent.com/assets/7837010/17436949/63d4ffec-5b38-11e6-90ee-68d2a1573e41.png)

###### Sample Response
```json
[
	"http://www.botreetechnologies.com": {
		"h1": [
			"Canvas To Cloud"
		],
		"h2": [
			"Productize",
			"Complex Problem Solving"
		],
		"h3": [
			"Objective",
			"Approach"
		],
		"link": [
			"http://www.botreetechnologies.com/canvas-to-cloud",
			"http://www.botreetechnologies.com/mission"
		]
	},
	"http://www.google.com": {
		"h1": [
			"Seach Engine guru"
		],
		"h2": [
			"Docs",
			"Calendar"
		],
		"h3": [
			"Connect",
			"Share"
		],
		"link": [
			"http://www.mail.google.com",
			"http://www.calendar.google.com"
		]
	}
]
```