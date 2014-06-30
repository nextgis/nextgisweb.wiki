==== Application Hosting Provision Design Statement.                                                 
                                                                                                     
    Herein I will have stated every component and process that is necessary and sufficient to        
    support multiple instances of an application (referred to as "the stack" later on) to            
    function, scale and to be instantiated in an automated fashion.                                  
                                                                                                     
= Definitions:                                                                                       
    - The stack = the application we would wish to run in each of the container instances            
      separately. Presumably it has:                                                                 
        - one chief (HTTP or uWSGI) outlet to communicate with the proxy.                            
        - (option) a number of socket backlets.                                                      
        - (option) a mounted file system storage.                                                    
    - Chief outlet = the primary means of container's communication with the world. It should be     
      proxy-connectable. If we choose nginx as a proxy, then [I believe] it could be uWSGI.          
                                                                                                     
= Prereq:                                                                                            
    - Management master (Puppet)                                                                     
    - DB (PostgreSQL)                                                                                
    - Master DNS resolver (unbound? dnsmasq?)                                                        
    - Master DHCP server (dnsmasq)                                                                   
    - Proxy (nginx)                                                                                  
    - lxc-control (that may be a shell script or a kind of web-front-end that communicates user      
      messages to the rest of the architecture)                                                      
                                                                                                     
= Story:                                                                                             
    - An initialization command is issued via lxc-control.                                           
    - Actions from the boot checklist are executed.                                                  
      * By that moment every prereq knows that there's a new instance to be dealt with.              
    - A container is lifted by lxc and appears on the net. It is automagically assigned an IP        
      address/mask and gateway by the master DHCP server, its nameserver set to the master DNS       
      resolver.  Simultaneously its name is being registered in the master DNS resolver.             
      * By that moment there is IP connection between the new instance and the rest of the world.    
    - The instance connects to the management master and is having been configured by it.            
                                                                                                     
= Boot checklist:                                                                                    
                                                                                                     
    /* These actions are taken away from the lxc template as they may require efforts that lay out   
     * if its scope, take for example the tasks of ensuring DNS/DHCP system's awareness of the       
     * newly ordered instance. */                                                                    
                                                                                                     
    - Create an image (LVM) at ~$name.                                                               
        - It should know its name (== $name == hostname) already.                                    
        - It should have puppet.                                                                     
    - Mount it in /var/lib/lxc/$name (via AUFS) over the base image.                                 
    - Grant ~user on pg db "user"                                                                    
                                                                                                     
= Preparation checklist:                                                                             
    - Compose an lxc template for the stack.                                                         
    - Teach puppet to configure the stack.                                                           
    - (nice 10) Teach puppet to configure applications listed in the prereq section.                 
                                                                                       