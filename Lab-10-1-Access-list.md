## Commands to create an access list
* (Config)#ip access-list (standard/extended) _Access List Name_
* (Config-std-nacl)# deny _NetMask_ _WildCard_
## Assigning the ACL to an interface
* ip access-group _ACL Name_ (in/out)