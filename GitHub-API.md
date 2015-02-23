##Available Data

###GitHub data is composed of three kinds of data: User info, Repo info, and Org info


- [User info](https://developer.github.com/v3/users/)
	- username 
	- email
	- payment info
	- repo list 
	- org list
	- following 
	- followers
- [Repo info](https://developer.github.com/v3/repos/): 
 	- Code, ie actual files
 	- Commits: 
 		- code
 		- timestamps 
 		- users 
 		- messages
 	- Wiki pages: 
 		- essentially equivalent to code files but stored in a separate repo named [<project>.wiki](http://stackoverflow.com/questions/15080848/how-do-i-clone-a-github-wiki)
 	- Issues: 
 		- issue numbers
 		- users
 		- timestamps
 		- messages
 		- status
 		- milestones 
 		- features
 	- Forks
 	- pull requests 
 	- watchers
 	- Contributor stats
 	- User/org ownership
- [Org info](https://developer.github.com/v3/orgs/)
	- repos
	- users

###The GitHub API provides a convenient way to access all of this data. It is documented [here](https://developer.github.com/v3/), and is fairly straightforward. 

---
## Authentication

- GitHub API on [authentication](https://developer.github.com/v3/#authentication) and more information on [oauth2](https://developer.github.com/v3/oauth/)
- [Satellizer](https://github.com/sahat/satellizer), token-based authentication module for AngularJS with built-in support for Google, Facebook, LinkedIn, Twitter, Yahoo, Windows Live authentication providers, as well as Email and Password sign-in. 
- [ngtoken-auth](https://github.com/lynndylanhurley/ng-token-auth), which inspired Satellizer and has Github authentication in its [demo](http://ng-token-auth-demo.herokuapp.com/)

![oath2 flow diagram](https://github.com/lynndylanhurley/ng-token-auth/raw/master/test/app/images/flow/omniauth-flow.jpg)


---

##Rate Limiting

###Every user is limited to 5000 requests/hour. 

This limitation is not as bad as it seems, however, since the rate is __per user__, not per application. In particular, if a user authorizes our site to access GitHub on their behalf, we can make 5000 requests in an hour on behalf of __that user__, and another 5000 for each other user. 

The best ways to avoid running into rate limits include caching as much as possible, using statistics, and using "free" conditional requests. We have written a request to Github for additional access, but have not heard anything as of yet.

The other major way of accessing GitHub data is through git itself, by cloning repos locally. This gives us all files, commits, timestamps, and Wikis, but not issues, forks, and per-user/org lists of repos. We also still need authentication for private repos. Still, this might be worth looking into if we want to compute statistics that GitHub doesn't have, or for certain rate-limit issues.