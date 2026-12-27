# Learning Log
### Milestone 0: Concepts

**Authorization vs Authentication**
Authentication : Who are you? 
Authorization : What are you allowed to do?
For example, user has to login to access an app - that's authentication, but what parts of app he can access - authorization. 
401 : I dont know who you are? So login.
403 : I know who you are but you are forbidden to access this.

**Sessions vs Tokens**
Session : It is like a coat-check ticket. Random ID exists in browser, but DB stores the actual details.
Tokens : It is like a signed letter containing the details, anyone holding it can access the details, but it cannot be modified unnoticeably.
We can cancel a session instantly, but token holds true until it expires. 

**OAuth vs OIDC vs SAML**
OAuth : It says - "This app can access my data", but it doesnt prove who is accessing the data.
OIDC : It is basically OAuth + ID token that says who has logged in and which app it is meant for
SAML : It does the same job as OIDC, but it uses XML instead.SAML is a separate, older standard, not a version of OIDC in XML. Its signed statement is called an assertion

**Why we create our own session after Microsoft Login**
Microsoft's ID token only tells us that an user has logged in, it's like a one-time message, not a pass for the whole day. So once we check it, we create a session to control how long she can stay logged in and when it expires.In situations where we have to cancel her session, we need to just delete the row in the database and her next click is instantly refused. But if we would have used the Microsoft's ID as her login cookie instead, we would have to wait until it expires in order for her session to be cancelled, because the server would have only checked its signature and expiry time.

**Something I got wrong or found surprising:**
I said we shouldn't use the ID token as a login cookie because it can be stolen and it expires. But both are true of sessions too: a session cookie can be stolen, and sessions also expire. The real difference is that we can cancel a session instantly, while an ID token checked only by signature and expiry stays valid until it runs out.