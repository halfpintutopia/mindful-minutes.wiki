# Using Django-AllAuth

## Option 1:

1. Install `django-allauth`

```shell
pip install django-allauth
```

2. Add `allauth` to your settings

```python
INSTALLED APPS = [
    "allauth",
    "allauth.account",
    'allauth.socialaccount',
    'allauth.socialaccount.providers.google',
]

# configure the authentication backends
AUTHENTICATION_BACKENDS = (
    'allauth.account.auth_backends.AuthenticationBackend',
    'django.contrib.auth.backends.ModelBackend',
)

ACCOUNT_EMAIL_REQUIRED = True
ACCOUNT_USERNAME_REQUIRED = False
ACCOUNT_AUTHENTICATION_METHOD = 'email'
ACCOUNT_EMAIL_VERIFICATION = 'optional'
LOGIN_REDIRECT_URL = '/'

SOCIALACCOUNT_PROVIDERS = {
    'google': {
        'APPS': [
	    {
		'client_id': os.environ.get("GOOGLE_CLIENT_ID"),
		'secret': os.environ.get("GOOGLE_SECRET"),
		'key': ''
	    },
	],
	'SCOPE': [
	    'profile',
	    'email',
	],
	'AUTH_PARAMS': {
	    'access_type': 'online',
	}
    }
}

```

3. Add `allauth` to URLs

```python
urlpatterns = [
    path('accounts/', include('allauth.urls')),
]
```



---


## Option 2:

1. Install `django-allauth`

```shell
pip install django-allauth
```

2. Add `allauth` to your settings

```python
INSTALLED APPS = [
    "allauth",
    "allauth.account",
    'allauth.socialaccount',
]
```

3. Ensure you have created a superuser and login to your `/admin` page.

4. In the left sidebar, you should see **Social Accounts**

**Social Accounts** > **Social applications** > **ADD SOCIAL APPLICATION**

5. Fill in the form and save:

  - Provider: Google
  - Name: (any)
  - Client id: See Setting up Google Cloud SSO
  - Secret key: See Setting up Google Cloud SSO
  - Key: (leave blank)

### References

- [How to Add Social Authentication Using Django-AllAuth To Your Django Project (Google OAuth Example)](https://medium.com/powered-by-django/add-social-authentication-django-allauth-google-oauth-example-d8d69a603356) by [Viktor Nagornyy](https://medium.com/@viktor)