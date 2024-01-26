# Django-AllAuth

## Google Cloud

### Setting up OAuth and Credentials

1. Login in to [Google Cloud Services](https://console.cloud.google.com)
2. Create a new Project
3. On the right sidebar, click on OAuth consent screen. 
   - Fill in form.
4. On the right sidebar, click on Credentials. 
   - Choose OAuth credit ID
   - Select Web application
   - Fill in the form
   - Click create
   - Add the following in your `.env` file
     - GOOGLE_CLIENT_ID=<CLIENT_ID FROM CREDENTIALS>
     - GOOGLE_SECRET=<CLIENT_SECRET FROM CREDENTIALS>

## Setting up Social Accounts

## Option 1:

1. Install `django-allauth`

    ```shell
    pip install django-allauth
    ```

2. Add `allauth` to your settings

    ```python
    INSTALLED_APPS = [
        ...,
        "allauth",
        "allauth.account",
        'allauth.socialaccount',
        'allauth.socialaccount.providers.google',
        ...,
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
        ...,
        path('accounts/', include('allauth.urls')),
        path('accounts/', include('allauth.socialaccount.urls')),
        ...,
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
    INSTALLED_APPS = [
        ...
        "allauth",
        "allauth.account",
        'allauth.socialaccount',
        ...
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

## Additional information

### File structure

```shell
my_django_project/
├── app/
├── project/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── templates/
│   ├── base.html
│   └── account/
│       ├── login.html
│       ├── signup.html
│       └── password_reset.html
└── manage.py
```

### References

- [How to Add Social Authentication Using Django-AllAuth To Your Django Project (Google OAuth Example)](https://medium.com/powered-by-django/add-social-authentication-django-allauth-google-oauth-example-d8d69a603356)
  by [Viktor Nagornyy](https://medium.com/@viktor)
- [django-allauth Docs | Social Accounts](https://docs.allauth.org/en/latest/socialaccount/index.html)