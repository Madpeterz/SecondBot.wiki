### Env setup
```
advert_X
	_title
	_attachment
	_content
	_notice [true|false]
	
	_group_X
	
	_active_days
	_active_hour
	_active_min
```
```
advert_1_title          =  15 mins to 2
advert_1_attachment	=  asdasdaasdasda
advert_1_content        =  asdasdasdasdasdasdasd
advert_1_notice		=  true
advert_1_group_1	=  uuid
advert_1_days		=  0,1,2,3,4,5,6
advert_1_hour		=  13
advert_1_min		=  45
`````

#### ```{X}```

***

the advert id (starting at 1)


#### ```{Y}```
***

the group id as part of an advert {X}


#### ```active_{X}_hour```
***

0 to 23

-1 for all hours


#### ```advert_{X}_min```
***

0 to 59

-1 for  0 and 30


#### ```advert_{X}_days```
***

0 to 6 [0 is monday] as a csv

for example 0,2,4,6


#### ```advert_{X}_notice```
***

true or false

if false only content is used sent to the groupchat

if true title and content [and optional attachment] are sent via notice


#### ```advert_{X}_group_{Y}```
***

the UUID of the group to send to