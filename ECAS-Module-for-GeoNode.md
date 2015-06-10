Welcome to the ECAS_GeoNode wiki!

1)	COPY AND PASTE django_cast FOLDER ON **/geonode**

2)	ADD IN **/geonode/geonode/settings.py**


<pre><code>CAS_SERVER_URL='https://ecas.ec.europa.eu/cas/login'</code></pre>

<pre><code>
AUTHENTICATION_BACKENDS = (
 'django.contrib.auth.backends.ModelBackend',
 'django_cas.backends.CASBackend',
'guardian.backends.ObjectPermissionBackend',
) 
</code></pre>

<pre><code>
CAS_EXTRA_LOGIN_PARAMS = {
    'assuranceLevel': "LOW",
    'ticketTypes': "SERVICE",
    'userDetails': "true",
}
</code></pre>

3)	ADD IN **/geonode/geonode/urls.py**

<pre><code>

 # ecas login
 url(r'^accounts/login/$', 'django_cas.views.login', name='login'),
 url(r'^accounts/logout/$', 'django_cas.views.logout', name='logout'),

</code></pre>

4)	ADD IN **/geonode/django_cas/models.py**

<pre><code>
from django.db import models
#from django.contrib.auth.models import User
from geonode.people.models import Profile as User
</code></pre>

5)	IN **/geonode/geonode/templates/base.html** (89)

Substitute: 


            <li>
              <a href="#" data-toggle="modal" data-target="#SigninModal" role="button" >
                {% trans "Sign in" %} 
              </a>
            </li>


With:

            <li>
              <a href="http://localhost/accounts/login" role="button" >
                {% trans "Sign in" %} 
              </a>
            </li>


