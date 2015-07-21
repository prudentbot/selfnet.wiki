#Prologue

This document outlines an alternative model for providing the functionality of social media/web applications such as Facebook or Twitter that builds on existing technology.  It seems like this model could confer some serious fundamental advantages in the way we use these services, but there are tons of “dark areas” where I haven’t thought about how or why things would be implemented in the way I’m outlining.  This isn’t laziness on my part as much as the fact that the ideas presented here suggest a thing of immense scope, and it’s hard for me to figure out how exactly I should be characterizing that thing.     

The purpose of this document is a distillation of my thoughts on the subject. My hope in writing this is to accrue feedback, and potentially to get other people thinking/interested in it.  At the moment I’m really excited about the potential advantages this system could bring, but I’m open to discouragement about its practicality.  If the feedback is encouraging, however, I’d be very interested in developing this technology in collaboration with others.  I’m hoping that this document at the very least presents something of philosophical interest.

We've been arbitrarily calling the thing "selfnet" but that's more in reference to a line of thinking than something with form.

#The story/ how it works:

A while ago this https://news.ycombinator.com/item?id=9615901 was posted on Hackernews.  The core of the idea is that it’s an API for personal data, so you’d have a url and some suburls that serve data that pertains to you.  

However, what I found truly interesting about this is the idea you can associate an identity with web address.  http://api.danielfang.org/ defines a person, and we can implicitly assume that all suburls of api.danielfang.org, such as http://api.danielfang.org/blog are also under Daniel Fang’s control.  
 
So the root of the idea is this: what if we used our personal APIs as the way of tying our identity to social media interactions?  We wouldn’t necessarily need an IP address for each person, because we can host the data directly from our APIs.

For example, prudentbot.me/posts/2 currently contains this

which is the 2nd piece of data that I’ve uploaded of the same schema.  The exact URL scheme doesn’t matter, the important part is that I can isolate a single piece of data.

Now, let’s say a website existed, with an API endpoint that allowed users to register personal APIs with it, and another endpoint that accepted URLs with individual pieces of data of a certain schema.  We could call it instagramclone.com, and visitors to it can get a nice client to view all the data as it comes in.  Maybe if you gave instagramclone.com a list of people you follow (whose identities are also tied to personal APIs) then it could just show those people’s posts.  So, essentially you can have the same functionality of Instagram, but with control over who own your content.  

Or here’s another alternative.  Let’s say an aggregator existed that just aggregated the URLs of people’s personal APIs.  People could submit their URLs to it, and if the result is formatted JSON, and if the url submitted had an email field with a valid email address in it, then the aggregator would send an email to that address asking the person to confirm.  If they confirmed, they would be added to the database.  Then, when the Instagram clone received the URL of some new piece of data, it could ask the identity aggregator if the URL given for the data was a suburl of a registered user.  If it is, add the data, if it isn’t, maybe return an error message to the submitter.  

The cool thing about this is that instagramclone.com could also refer to the same identity aggregator as twitterclone.com, making the same email-verified “login” effective for both services.  

Now, let’s keep adding to the example.  Say people start flagging data as inappropriate, like so 
[]
which is obviously uploaded via personal API.  Then there could be an aggregator that took inappropriate material flags and combined them with the twitter aggregator to create a filtered Twitter.  Users could then have the choice of whether they wanted to look at a filtered or unfiltered version of the same content.  

It goes without saying that all these processes can be implemented with the underlying mechanics completely abstracted away from the user, so they still interact with these services the same way they interact with social media currently.  In fact, the aggregators could even have an endpoint that serves schemas, and clients can be made that construct forms from those schemas, and such a client could be used for multiple different services.  Also, this definitely goes without saying, but services can be made for the management of this data.  https://www.servant.co/, which was featured in the Me API Hackernews post, is attempting to do something analogous.  But since your identity is tied to a URL, it is possible to just create the service yourself, meaning that you have control over how much control you have over your own data.  

#Reasons I think this could be important and other thoughts (less technical, more speculative):

One way of looking at the current model of creating social media is as follows
1. Social media creators guess that there is a market for people articulating themselves in a certain way
2. They build the thing top to bottom
3. They try to get people to use it

The model I’m proposing sort of subverts this process, because people just articulate themselves as they want to and services would be built around an already proven market for that kind of articulation.  It’s not quite as simple as simply express yourself and service is created, but the process would definitely bring the creation of services closer to expression.  

Let’s think about instagramclone.com again.  It was possible for us to tie user registration into the same service, but there was power in the ability of instagramclone.com to pull its information from the identity aggregator, because it made the email verified account data modular.  In this system, a service that wanted to replicate Instagram functionality could be the composite of many different aggregators, which would be better for the user because it would mean that the data wouldn’t be restricted to a particular service.  For example, you can have an aggregators that do linear or nonlinear comments, that allow tags or not, that show all data or only data from people that have mutual friendship, or are subjected to all kinds of different lists with different semantics, and the end services can be comprised of components from all these different aggregators depending on the users’ preference.

Additionally, it seems like this system gives people the ability to further and further define or categorize data with no restraint, which can solve a lot of the inherent limitations of current web architecture for organizing data.  It’s sort of like how posting a link to a subreddit makes the data contained in that link additionally characterizable, except that in this case the “posting of a link to a subreddit” is a point of data in it of itself, which is capable of being operated on, and usable in contexts that are independent from its original intention.  

