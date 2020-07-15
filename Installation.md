**Currently not released, this will not work**
  
first download the snap with:  
```sudo snap install mc-as-a-service```  
  
A connection must be made between the service and user app:  
```sudo snap connect mc-as-a-service:dbus-plug mc-as-a-service:dbus-slot```
  

From there you can manage the service with the normal snap service commands:
```
sudo snap start mc-service  
sudo snap stop mc-service
sudo snap logs mc-service
etc...
```  

To control the service, use the mc-manager app described in the [usage](mc-as-a-service/wiki/Usage)
