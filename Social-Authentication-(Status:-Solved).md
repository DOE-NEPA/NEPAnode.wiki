# Desired Social Services to be used:
* Linkedin
* Google

# Django Apps - Under Consideration
## [django-allauth](http://www.intenct.nl/projects/django-allauth/)
_Pros_
Supports registering users directly through Django and/or through Social Auth
_Cons_
Limited support for manipulating user info (such as groups in those services, etc.)
Unknown wheter 'whitelisting' of .gov email addresses is currently supported
[Video tutorial on installation of django-allauth](https://godjango.com/65-starting-with-django-allauth/)

## [python-social-auth _formally django-social-auth_](http://psa.matiasaguirre.net/)
Well supported but overkill for simple auth to register new users

* [HOWTO Facebook](https://developers.facebook.com/docs/facebook-login/v2.2)
* [HOWTO Google ](https://developers.google.com/accounts/)
* [Docs Google](https://cloud.google.com/docs/)
* [APIs Google](https://developers.google.com/apis-explorer/#p/)
* [Plus Google*](https://developers.google.com/+/)
* [HOWTO Linked In](http://developer.linkedin.com/apis)
* [HOWTO Twitter](https://dev.twitter.com/overview/documentation)

---

# Update as of 3/31/15

Successfully installed python-social-auth (0.2.26 - Master Branch) we now offer social authentication after the successful integration of django-leaflet-storage and leaflet-storage which uses the uMAP project as its django project. uMAP offers social authentication and recently moved from django-social-auth to python-social-auth using this commit as a guide - https://github.com/yohanboniface/uMap/commit/40d5ac7e3afae8c38813e91731a648d29b844ee9 

Added configuration settings to support authentication via Google/Github/Linkedin. 

http://54.197.226.56/account/signup/

Users will be able to single sign on with Linkedin and Google for both MapWarper and NEPAnode2 site (eventually extend to Projects site)

  