`JonDo` is automatically started when `JonDoBrowser` starts up.  
By default, `JonDo` is turned off when `JonDoBrowser` shuts down.  
This can be changed in `about:config` page in `JonDoBrowser`.  
`extensions.JonDo.automatic_shutdown` item is a boolean value whose default value is `true`.  
When this value is `true`, `JonDo` will be turned off when `JonDoBrowser` shuts down.  
When this value is `false`, it will continue to run when `JonDoBrowser` shuts down.  
During update/downgrade, `JonDo` will be turned off regardless of this configuration.  