## Backgroud

For the social login usage, 3-rd party OAuth2 Client Application is able to make use of Google Cloud Platform as follows.
We know, there are a couple of step what we should do on the "Google Cloud Platform Console" > APIs & Services.

* Credentials > OAuth 2.0 Client IDs : Issue new client id/secret
* OAuth consent screen : Check 'Scope for Google APIs' 


> The default scope ('email' , 'profile', 'openid') would be loaded on Authentication context of Spring Security as stuff like 'authorities' as below Google's definition. <br>
> As a type of OidcUserAuthority (Open ID Connect 1.0 spec)
> * ROLE_USER
> As a type of SimpleGrantedAuthority (OAuth2 spec)
> * SCOPE_https://www.googleapis.com/auth/userinfo.email
> * SCOPE_https://www.googleapis.com/auth/userinfo.profile
> * SCOPE_openid


## Takeaways : How it dose works from the a each user information point of view.

<img width="1204" alt="스크린샷 2021-01-20 오후 7 27 40" src="https://user-images.githubusercontent.com/10162969/105162241-af84dd00-5b55-11eb-91fe-525e21b5e1d7.png">
