Inspired by the serverless-stack guide: http://serverless-stack.com/ 

Bucket: Store static HTML5 react.js page
Cognito: Manage users
Lambda: Simple Crud backend
DynamoDb: NoSql database (Currently only using document noSql)

Near future: 
Use https://aws.amazon.com/sqs/ to create message system between users. 
Then store history... probably in bucket. 
But will that not duplicate data? because both users will have their own copy of the message. 


Future: 
Every lambda have a check permission lambda, then a https://aws.amazon.com/sns/pricing/ then at least on do work lambda. 

how to return values? 
Return an id an wait, but that will only make sense with heavy operations. 

No let every lambda create an event on https://aws.amazon.com/sns/pricing/, then we can always later put more events on. 