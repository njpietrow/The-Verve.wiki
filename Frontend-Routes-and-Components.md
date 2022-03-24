## Frontend Routes

+ `/`
	+  `Homepage`
+ `/account`
  + `Account`    
+ `/login`
  + `SessionForm`
+ `/register`
  + `SessionForm`
+ `/collections`
  + `ProductIndex`
    + `ProductIndexItem`
+ `/collections/:id`
  + `ProductShow`
    + `ReviewIndex`
    + `ReviewForm`
+ `/cart`
  + `CartIndex`
    + `CartIndexItem`


* `Header` 
  * appears at top of page on all routes
  * includes links to `/cart`, `/account`, and `/`
  * includes nav bar with links to view collections
* `Footer`
  * appears at bottom of page on all routes
  * includes mission statement, company info
