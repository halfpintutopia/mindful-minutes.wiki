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
```

3. Add `allauth` to URLs

```python
urlpatterns = [
    path('accounts/', include('allauth.urls')),
]
```



## Option 2:



### References

- [How to Add Social Authentication Using Django-AllAuth To Your Django Project (Google OAuth Example)](https://medium.com/powered-by-django/add-social-authentication-django-allauth-google-oauth-example-d8d69a603356) by [Viktor Nagornyy](https://medium.com/@viktor)