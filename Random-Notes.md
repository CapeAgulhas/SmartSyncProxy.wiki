Incoming connections will have

1. IP Address of Source  (Will be checked to ensure this is within the range of allowed IPs. Thats to prevent people on Wifi using the proxy due to poorly implemented apps) 
2. Host to Connect To  (This will be checked against whitelist and will be mapped to the AppID)

Additional Headers that will be required are

1. AppID: UniqueID for the application
2. NetworkLocation: MCC/MNC/LAC/CELLID
3. AppUserID: UniqueID that the App uses to identify the user
4. NetworkAuthKey : Key that the Operator uses to ensure that this user has access to the proxy (NA for Free Apps)
5. AppAuthKey : Key that the application uses to ensure that the user has access to the proxy (Optional) 

Network Auth Key (NAK) is used to ensure that only paid users has access to this proxy for accessing via the app, This is to prevent misuse of proxy and loss of revenue to the carrier. This is not required for apps that free to the end user. 

AppAuth key (AAK) ensures that the Appserver will Authorize the access for an App to the proxy. This is especially useful in instances where the App Developer is paying for bandwidth and does not want to allow misuse of the proxy.

Proxy is always located at primary.MCC.MNC.SSP.smartraffic.mobi backup is located at secondary.MCC.MNC.SSP.smartraffic.mobi

API for checking Bandwidth Availability is at primary.MCC.MNC.BM.Smartraffic.mobi
API for checking NAK is at primary.MCC.MNC.NAK.Smartraffic.mobi
API For checking AAK is at primary.APPID.AAK.Smartraffic.mobi

LogShipping is done to Operator at primary.MCC.MNC.Logs.Smartraffic.mobi via SFTP
Logshipping is done to AppDev at primary.AppID.Logs.Smartraffic.mobi via SFTP 

In case of trouble reaching the server, secondary servers can be reached by replacing the primary with secondary in the hostname.  


