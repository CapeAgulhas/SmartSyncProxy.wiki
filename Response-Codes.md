In context of the Proxy, the response codes mean the following. Where applicable suggested action is shown.


401	Unauthorized	: Means that the client based on its IP is not authorized to access the proxy. This happens when you are on Wifi or on another network that is not registered with the Proxy. 

402	Payment Required : Means that the payment was never made or another payment is due.  Without which the proxy will not allow access.  Application should check payment and validity and prompt for payment. 

403	Forbidden	: Means that the AppServer has rejected the access. Check the App Authentication Tokens. 

407	Proxy Authentication Required	: Means that the MCC/MNC/LAC Details are missing.  Headers must be addeded to continue.  

500	Internal Server Error The server has encountered a situation it doesn't know how to handle.  You should try after few minutes. 

503	Service Unavailable	along with estimated time for availbility.  The app should attempt connect after the expiry of that time or if there is a change in CellID information. 

511	??? Network Authentication Required	The 511 status code indicates that the client needs to authenticate to gain network access.
