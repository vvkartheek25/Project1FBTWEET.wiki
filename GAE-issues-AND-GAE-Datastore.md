**GAE Issue**

Initially we faced a lot of issues with GAE Datastore, whenever the tweet is posted or sent , it is not stored in the Game.The Data should be dynamically stored. Later, we figured out the issue. We resolved it by  giving it the permissions in the facebook developer page under OAUTH.
We already sent a mail to everyone about this issue( facing issues regarding the GAE datastore because it was not storing the tweets I sent. To make your datastore store data dynamically make sure you give it the permissions in the facebook developer page under OAUTH. And to access the GAE datastore we are creating that in our eclipse .jsp file by giving the GAE app URL under the class createTweet: )

###  GAE Datastore