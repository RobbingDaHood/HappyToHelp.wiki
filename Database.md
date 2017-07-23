http://docs.aws.amazon.com/amazondynamodb/latest/gettingstartedguide/GettingStarted.NodeJs.03.html 
http://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html

Event database: 

Important indexes: 
Event Id
Event timestamp
Event location 

AWS: 
Dynamo: https://aws.amazon.com/dynamodb/pricing/ 
Seems to be the cheapest option. 

You can add indexes after the table have been created: So I wont worry about that now :) 
http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html

https://stackoverflow.com/questions/25606135/how-to-add-a-column-in-dynamodb 

It is the lambda code that will create attributes. When the attributes are created, then we can make secondary indexes on them. Every index can index one or two attributes. Every secondary index will cost money. We can still query non indexed, but it will be very slow (and such expencive in lambda computing time, likely?). 

Will create table for every kind of Event: 
One time event with deadline (1. version) 
Reacurring events (1. version will just make many of the first time, later it will gets its own table) 


Geospacing: 
https://aws.amazon.com/blogs/mobile/geo-library-for-amazon-dynamodb-part-1-table-structure/ 
https://www.npmjs.com/package/dynamodb-geo 

But what about road network? 
Can Ig et every event within 30 minutes cykling? 