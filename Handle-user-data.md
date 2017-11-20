Table with all user data, everybody can access them (When have sub ID) But only the user himself can edit it. (Okay idea) 

But maybe before my Front end developer gets started, then there is another solution to share user data. 

***********************************

http://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_GetUser.html 

Db has user tokens, but translate them in lambda before returning them. 