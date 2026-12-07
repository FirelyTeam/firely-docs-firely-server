.. _firely_auth_settings:

Firely Auth Settings
====================

Firely Auth can be configured extensively. This page lists all the settings and refers to some detail pages for some of the sections.

Settings files and variables
----------------------------

Just like Firely Server itself, Firely Auth features a hierarchy of settings files and variables. From lowest to highest priority:

- ``appsettings.default.json`` - This comes with the binaries (and in the Docker container) and contains sensible defaults for most settings. 
  You can change this file, but it might accidentally be overwritten upon a new release. Instead, put your settings in one of the following places.
- ``appsettings.instance.json`` - This file is meant to override settings for this instance of Firely Auth. You can create this file yourself by copying (parts of) ``appsettings.default.json``.
- Environment variables with the prefix ``FIRELY_AUTH_`` - Use environment variables to more easily configure settings from CI/CD pipelines, secure vaults etc.

Unsure how to name your variables? This works the same as with :ref:`configure_envvar`.

.. _firely_auth_settings_envvar_arrays:

Lists of objects, such as the identity providers, are set with the index of the entry as part of the variable name, starting at zero. For example, the client secret of the first and second entry of ``ExternalIdentityProviders:IdentityProvider`` is set with ``FIRELY_AUTH_ExternalIdentityProviders__IdentityProvider__0__ClientSecret`` and ``FIRELY_AUTH_ExternalIdentityProviders__IdentityProvider__1__ClientSecret``. The names are not case-sensitive. Keep in mind:

- A list that is set with environment variables replaces the whole list from the lower-priority settings files. The entries are not merged one by one. With several identity providers, set at least one variable for each index, or the entries without a variable are dropped. The other settings of an entry that has a variable are still taken from the settings file.
- The index is the position of the entry in the list, not a name. If you reorder the entries in the settings file, the secrets from the environment variables are attached to other identity providers. Change the variables together with the order.
- Firely Auth does not read a setting from a mounted secret file. Pass the value in an environment variable.

If you are working with deployments on Azure or AWS, it is necessary to load any configuration in a separate folder in the root of Firely Auth. Providing a folder for your settings files also works the same as with :ref:`configure_settings_path`, but then using the environment variable ``FIRELY_AUTH_PATH_TO_SETTINGS``.

Firely Auth and the Firely Server $versions operation
-----------------------------------------------------

When using SMART with Firely Auth as the authorization server, ensure that the ``RequireAuthorization`` setting for the ``$versions`` operation is set to ``Never`` in the operation configuration. 

This setting allows Firely Auth to correctly detect the default FHIR version and connect to Firely Server to retrieve the ``CapabilityStatement``.

Since ``$versions`` only returns the enabled FHIR versions and does not expose any sensitive information, it is safe to make this operation accessible without authorization.

Sections
--------

.. _firely_auth_settings_license:

License
^^^^^^^

Use the License settings to set the location to the license file. A relative path is evaluated relative to the executable ``Firely.Auth.Core.exe``.
You can use the same license file that came with Firely Server.

.. code-block:: json

  "License": {
    "LicenseFile": "./firelyserver-license.json"
  },


.. _firely_auth_settings_kestrel:

Kestrel
^^^^^^^

Kestrel is the web server that is integrated into Firely Auth, just like for Firely Server. We recommend to run both behind a :ref:`reverse proxy <deploy_reverseProxy>`.
Nevertheless you can control the settings for Kestrel.

.. code-block:: json
    
  "Kestrel": {
    "Endpoints": {
      "HttpsFromPem": {
        "Url": "https://localhost:5101",
        "SslProtocols": [ "Tls12", "Tls13" ],
        "Certificate": {
          "Path": "cert.pem",
          "KeyPath": "cert-key.pem"
        }
      }
    }
   },
 
These settings are not Firely Auth specific, and you can read more about them in the `Microsoft documentation <https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints>`_.
In that documentation you can also read how to use the ``Https`` setting instead of ``HttpsFromPem`` to use a ``.pfx`` file for your SSL certificate.

Note: you can configure a http endpoint like:

.. code-block:: json

    "Http": {
      "Url": "http://localhost:5100"
    },

But this is not supported when you do not use a proxy in front of the application that exposes it to the outside world over ``Https``. 
Without a proxy, this would lead to security issues and the authorization flow not working properly.  

.. _firely_auth_settings_clientcertificates:

Client certificate validation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When a reverse proxy terminates mutual TLS and connects to Firely Auth with its own client certificate, you can restrict which client certificate a Kestrel HTTPS endpoint accepts. By default, with empty lists and ``NoCheck``, Kestrel validates a client certificate against the trust store of the machine or container.

.. code-block:: json

  "ClientCertificateValidation": {
    "AllowedThumbprints": [],
    "TrustedCaCertificates": [],
    "RevocationMode": "NoCheck"
  },

The section only applies to an endpoint under ``Kestrel:Endpoints`` that asks for a client certificate, with ``ClientCertificateMode`` set to ``RequireCertificate`` or ``AllowCertificate`` on the endpoint or under ``Kestrel:EndpointDefaults``. Use ``RequireCertificate``: with ``AllowCertificate``, a client that presents no certificate at all is still accepted, because the settings below only check a certificate that is presented.

.. code-block:: json

  "Kestrel": {
    "Endpoints": {
      "HttpsFromPem": {
        "Url": "https://0.0.0.0:5101",
        "ClientCertificateMode": "RequireCertificate",
        "Certificate": {
          "Path": "cert.pem",
          "KeyPath": "cert-key.pem"
        }
      }
    }
  },

- ``AllowedThumbprints``: the thumbprints of the accepted client certificates, SHA-1 (40 characters) or SHA-256 (64 characters), matched against the client's own certificate. Case, whitespace and colons are ignored. A matching thumbprint is not enough by itself: the certificate must also chain up to a trusted CA. Without ``TrustedCaCertificates`` that is the trust store of the machine or container. A private CA must therefore either be trusted there or be listed in ``TrustedCaCertificates``. A thumbprint alone does not establish trust for a self-signed certificate.
- ``TrustedCaCertificates``: paths of PEM or CER files with the CA certificates a client certificate must chain up to. A relative path is relative to the content root, like the path of a Kestrel certificate. When set, only these CAs are trusted and the trust store of the machine or container is ignored. At least one must be a root (self-signed) CA certificate. List the intermediate CA certificates too, or have the client send them along with its own certificate: Firely Auth never downloads a certificate.
- ``RevocationMode``: ``NoCheck`` (default), ``Online`` or ``Offline``. With ``Online`` or ``Offline``, a certificate whose revocation status cannot be determined is rejected, for example when a private CA publishes neither a CRL nor an OCSP responder. Setting ``RevocationMode`` without either list turns on the revocation check for certificates the operating system trusts.

When both lists are set, a client certificate must satisfy both: it chains up to one of the listed CAs and has one of the listed thumbprints. A certificate whose extended key usage does not include client authentication is rejected.

Firely Auth does not start when the section is used but none of the HTTPS endpoints under ``Kestrel:Endpoints`` asks for a client certificate, or when a setting is invalid: a malformed thumbprint, a missing or unreadable CA file, an unknown setting name, a list given as a single value, or an unknown ``RevocationMode``. With environment variables, give each list entry its index, for example ``FIRELY_AUTH_ClientCertificateValidation__TrustedCaCertificates__0``. An HTTPS endpoint that does not ask for a client certificate, and an HTTP endpoint, are logged as a warning at startup, because their clients are not checked. When ``Kestrel:Endpoints`` is empty, for example because the endpoints are set with ``ASPNETCORE_URLS`` or ``--urls``, Firely Auth only logs a warning and starts without checking any client certificate.

While the section is used, TLS session resumption is turned off on the endpoints, so each connection does a full TLS handshake. This costs little for a reverse proxy that keeps its connections open. A client certificate that a reverse proxy forwards in a header is not supported, and IIS hosting is not covered.

A rejected client certificate is logged at ``Debug``, with its thumbprint and the reason, so that unauthenticated clients cannot fill the log. To see these lines, set the level of ``Firely.Auth.Core.Infrastructure.ClientCertificateValidator`` to ``Debug`` in ``logsettings.instance.json``. Subjects of certificates and key material are never logged.

.. _firely_auth_settings_proxyheaders:

Proxy headers
^^^^^^^^^^^^^

When running Firely Auth behind a reverse proxy, you can enable the use of ``X-Forwarded-*`` headers to get the correct client IP address and protocol. This setting is comparable to the :ref:`setting in Firely Server <X_Forwarded_Host>`. 

.. code-block:: json

  	"ReverseProxySupport": {
		"Enabled": false,
		"TrustedProxyIPNetworks": [] // Add "0.0.0.0/0" to trust reverse proxies with any IP address (for testing purposes only)
	},

- ``Enabled``: true / false - Enable or disable the use of X-Forwarded headers. 
- ``TrustedProxyIPNetworks``: List of IP networks that are trusted to set the X-Forwarded headers.

If ``ReverseProxySupport`` is disabled or if the request originates form an IP Network that is not trusted, Firely Auth will use the connection information from the incoming request and ignore the ``X-Forwarded-*`` headers. 

Firely Auth logs a ``Warning`` when it ignores the ``X-Forwarded-*`` headers of a request, naming the remote IP address and the setting to change. Behind a load balancer or Azure App Service, ignored headers lead to a wrong scheme or host, for example an ``http://`` redirect URI. If your reverse proxy does not run on localhost, add the address or network of your reverse proxy (not the address of a client) to ``TrustedProxyIPNetworks`` in ``appsettings.instance.json``.

- With ``Enabled`` set to ``true``, the warning is logged for a request that still carries ``X-Forwarded-For``, ``X-Forwarded-Proto``, ``X-Forwarded-Host`` or ``X-Forwarded-Prefix`` because it did not come from a trusted proxy. Nothing is logged when ``TrustedProxyIPNetworks`` is empty, because every caller is then trusted.
- With ``Enabled`` set to ``false``, the warning is logged for a request with ``X-Forwarded-Proto``, ``X-Forwarded-Host`` or ``X-Forwarded-Prefix``, and points to ``Enabled``. ``X-Forwarded-For`` alone is not reported, and nothing is reported when ``ASPNETCORE_FORWARDEDHEADERS_ENABLED`` makes ASP.NET Core apply the headers.
- While ``TrustedProxyIPNetworks`` only trusts localhost (the default), one ``Information`` line at startup points to this setting. No action is needed if your reverse proxy runs on localhost.

The warning is logged at most once per remote IP address per 10 minutes, for at most 1000 addresses per 10 minutes. Only the remote IP address is logged, no headers or other request data. The warnings have their own log category, ``Firely.Auth.Core.Middleware.UntrustedForwardedHeadersMiddleware``, so you can change their level under ``Serilog:MinimumLevel:Override`` in ``logsettings.instance.json``.

.. _firely_auth_settings_requestorigin:

Request origin logging
^^^^^^^^^^^^^^^^^^^^^^

To show how users arrive at the login, Firely Auth logs one ``Information`` line starting with ``Request origin:`` for each ``GET`` of the login page (``/login``), the authorize endpoint and the discovery document, with the ``Referer`` and ``User-Agent`` of the request. It also logs the scheme of each external login challenge and the user agent of each local login attempt, and whether the login is a front-page login or for which client.

.. code-block:: json

  "RequestOriginLogging": {
    "LogFullReferer": false
  },

- ``LogFullReferer``: ``false`` (default) logs only the origin of the ``Referer``: scheme, host and port. ``true`` also logs the path and query of the referring page, which can carry that page's own sensitive data.

This adds one log line per login page load, authorize request, discovery request and login attempt. If you use the discovery document as a health probe, that is one line per probe. To turn off the page, authorize and discovery lines, set ``Firely.Auth.Core.Middleware.RequestOriginLoggingMiddleware`` to ``Warning`` in ``logsettings.instance.json``. No passwords, tokens or client IP addresses are logged.



.. _firely_auth_settings_account:

Account
^^^^^^^

These settings control the account specific options:

.. code-block:: json

  "Account": {
    "AuthenticationCookieExpiration": "01:30", // [ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws] (provide days or timespan)
    "AdminReauthenticationWindow": "00:30", // [ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws] (provide days or timespan)
    "Password": {
      "RequireDigit": true,
      "RequiredLength": 12,
      "RequireUppercase": true,
      "RequireLowercase": true,
      "RequireNonAlphanumeric": false
    },
    "Lockout": {
      "LockoutPeriod": "00:05", // [ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws] (provide days or timespan)
      "MaxFailedAccessAttempts" : 5 
    }
  },

- ``AuthenticationCookieExpiration``: Specifies how long the authentication cookie is valid. You can specify just a number that specifies the days the token is valid, or you can provide a timespan. The expiration is sliding. The login session is stored on the server, in the ``ServerSideSessions`` table of the user store, and the cookie only holds a key to it. Logging out deletes the session, so a copy of the cookie cannot be used afterwards. Expired sessions are removed every 10 minutes.

- ``AdminReauthenticationWindow``: Specifies how long after logging in an admin can make changes in the admin UI or the admin API before having to confirm their identity again. The default is ``00:30`` (30 minutes). It must be greater than zero, or Firely Auth does not start. The window counts from the login, not from the last activity, so it also applies to a session the admin keeps active. Reading data is not affected: after the window, a ``POST``, ``PUT``, ``PATCH`` or ``DELETE`` on the admin API is refused with ``401`` and the code ``reauthentication_required``. The admin UI then asks the admin to confirm their identity:

  - An admin with a local account enters their password and, with two-factor authentication, an authentication or recovery code, and the admin UI then saves the change. Wrong entries count towards the account lockout.
  - An admin who logs in through an external identity provider logs in there again. This leaves the page, so changes that were not saved are not kept: the admin copies them before continuing, and enters and saves them again after returning. Firely Auth requests this with ``prompt=login`` and ``max_age=0``, and refuses the confirmation when the identity provider returns no ``auth_time`` claim, or one from before the confirmation started. Make sure the identity provider honours these parameters and returns ``auth_time``, or its admins cannot make changes after the window.

  A confirmation only counts for the browser that made it and for the current login session; it is stored in a cookie of its own, ``FA.IdentityConfirmation``, which is deleted on logout. Clients that call the management API with the ``client_credentials`` grant are not affected.

- ``Password``: Here you can specify where the user passwords must comply to.

- ``LockoutPeriod``: Specifies how long the user will be locked out from trying to login. You can specify just a number that specifies the days the token is valid, or you can provide a timespan.

- ``MaxFailedAccessAttempts``: Specifies after how many login attempts the account will be locked out. Wrong passwords and two-factor codes entered while signed in, when enabling or disabling two-factor authentication or changing the password, count as failed attempts too. A correct entry resets the count. The failure that locks the account also signs the user out.

.. _firely_auth_settings_email:

Email
^^^^^

These settings are the configuration settings for the email client Firely Auth uses to send emails to users.
Currently SMTP and SendGrid are the supported email clients.

.. code-block:: json

  "Email": {
    "Type": "Smtp",
    "FromEmailAddress": "", 
    "EmailTemplateFolder": "./Templates/EmailTemplates",
    "ActivateAccountEmailSubject": "Firely Server account activation.",
    "ForgotPasswordEmailSubject":  "Firely Server forgot password.",
    "SecurityNotificationEmailSubject": "Firely Auth account security change",
    "RepresentativeInvitationEmailSubject": "Your account invitation",
    "RepresentativeRegisteredEmailSubject": "You have been registered as a representative",
    //,"Smtp": {
    //	"Server": "",
    //	"Port": 0,
    //	"RequiresAuthentication":true,
    //	"User": "",
    //	"Password": "",
    //	"UseSsl": true,
    //	"SocketOptions" : null, // one of: null, "None", "Auto", "SslOnConnect", "StartTls", "StartTlsWhenAvailable"
    //	"AuthenticationMode": "Password", // or "OAuth2ClientCredentials"
    //	"OAuth2": { // only used when AuthenticationMode is "OAuth2ClientCredentials"
    //		"TenantId": "",
    //		"ClientId": "",
    //		"ClientSecret": "", // set either ClientSecret or ClientCertificatePath
    //		"ClientCertificatePath": "",
    //		"ClientCertificatePassword": "",
    //		"Scope": "https://outlook.office365.com/.default",
    //		"AuthorityHost": "https://login.microsoftonline.com/"
    //	}
    //}
    //,"SendGrid": {
    //    "ApiKey": ""
    //}
  },

- ``Type``: The type of email client: ``Smtp`` or ``SendGrid``. 
- ``FromEmailAddress``: The email address to use as sender.
- ``EmailTemplateFolder``: The path to email templates that are used. These use the liquid format (https://shopify.github.io/liquid/). You can change these templates and store them in a folder that does not get overwritten when you update Firely Auth. You should not change the name of the template files, and only the variables that are used in the original template are available to use in custom templates.
- ``ActivateAccountEmailSubject``: The subject that will be put in account activation emails.
- ``ForgotPasswordEmailSubject``: The subject that will be put in forgot password emails.
- ``SecurityNotificationEmailSubject``: The subject of the email that tells a user that two-factor authentication was enabled or disabled on their account, or that their password was changed or reset. The body comes from the template ``securitynotification.liquid``. If you use your own ``EmailTemplateFolder``, it has to contain this template: without it, no notification is sent and a warning is logged. The change itself still goes through.
- ``RepresentativeInvitationEmailSubject``: The subject of the email that invites a representative to sign in, see :ref:`firely_auth_dar_onboarding`. The default is ``Your account invitation``. The body comes from the template ``representativeinvitation.liquid``. It contains no patient information: the template only receives the person's name (``Name``), their email address (``Email``) and the sign-in link (``Link``). If you use your own ``EmailTemplateFolder``, it has to contain this template: without it, the invitation is not sent and an error is logged. Escape the values in a custom copy with ``| escape``, as the shipped template does.
- ``RepresentativeRegisteredEmailSubject``: The subject of the email that tells an existing ``Patient`` that their account was registered as a representative, when the representative API returns that account, see :ref:`firely_auth_dar_onboarding`. The default is ``You have been registered as a representative``. The body comes from the template ``representativeregistered.liquid``. It contains no patient information: the template only receives the person's name (``Name``) and their email address (``Email``). If you use your own ``EmailTemplateFolder``, it has to contain this template: without it, this email is not sent and a warning is logged. The representative API still answers ``200 OK``.
- ``Smtp``: Fill these settings when you use the ``Smtp`` type. If the ``Port`` has a value of ``0``, then the ``SocketOptions`` parameter is used to determine the default port to connect to. The default port used with ``SslOnConnect`` is ``465``. All other values will use a default port of ``25``. If the ``SocketOptions`` has a value of ``null`` or ``Auto``, then the ``Port`` is used to determine the default security options. If the ``Port`` has a value of ``465``, then the default options used will be ``SslOnConnect``. All other values will use ``StartTlsWhenAvailable``.
- ``Smtp:AuthenticationMode``: how Firely Auth authenticates to the SMTP server.

  - ``Password`` (the default): with ``User`` and ``Password``, when ``RequiresAuthentication`` is ``true``. Use it for SMTP servers that accept a password, and for SendGrid's SMTP relay.
  - ``OAuth2ClientCredentials``: as the mailbox in ``User``, with an OAuth2 access token that Firely Auth gets for an Entra application registration with the client credentials grant (SASL XOAUTH2). Use it for Exchange Online, see :ref:`firely_auth_settings_email_exchange`. ``RequiresAuthentication`` and ``Password`` are ignored in this mode, and ``User`` is required.

- ``Smtp:OAuth2``: the application registration, only used with ``OAuth2ClientCredentials``.

  - ``TenantId``: the directory (tenant) id of the application registration. Required.
  - ``ClientId``: the application (client) id. Required.
  - ``ClientSecret``: a client secret of the application. Set either this or ``ClientCertificatePath``. Supply it through the environment variable ``FIRELY_AUTH_Email__Smtp__OAuth2__ClientSecret`` or a key vault, not in a settings file.
  - ``ClientCertificatePath``: the path to a PFX file with a client certificate of the application and its private key. A relative path is relative to the content root, as for the certificate of a Kestrel endpoint.
  - ``ClientCertificatePassword``: the password of the PFX file, if it has one.
  - ``Scope``: the scope of the access token. The default is ``https://outlook.office365.com/.default``.
  - ``AuthorityHost``: the Entra endpoint that issues the token. The default is ``https://login.microsoftonline.com/``.

  Firely Auth does not start when a required value is missing, when both or neither of ``ClientSecret`` and ``ClientCertificatePath`` are set, or when the certificate file does not exist. It requests no token at startup, so a wrong tenant, application id or secret shows as an error in the log at the first email. It logs one ``Information`` line at startup with the SMTP server, the mailbox, the application id and the tenant. The secret, the certificate password and the token are never logged. A new secret or certificate takes effect after a restart.
- ``SendGrid``: Fill this setting when you use the ``SendGrid`` type.

.. _firely_auth_settings_email_exchange:

Sending email through Exchange Online
"""""""""""""""""""""""""""""""""""""

Microsoft turns off SMTP AUTH with a password (Basic authentication) for existing Exchange Online tenants by default at the end of December 2026. Firely Auth then has to sign in to Exchange Online with OAuth2. Set it up as follows:

#. In Entra ID, register an application.
#. Under **API permissions**, add **APIs my organization uses** > **Office 365 Exchange Online** > **Application permissions** > ``SMTP.SendAsApp``, and grant admin consent.
#. Give the application a client secret or a certificate.
#. Register the application's service principal in Exchange Online, in Exchange Online PowerShell. Take the Object ID from **Enterprise applications**, not from **App registrations**:

   .. code-block:: powershell

      New-ServicePrincipal -AppId <application id> -ObjectId <object id>

#. Give the service principal access to the mailbox Firely Auth sends from. Use a dedicated mailbox, such as a no-reply address:

   .. code-block:: powershell

      Add-MailboxPermission -Identity "no-reply@contoso.com" -User <service principal id> -AccessRights FullAccess

   If ``Email:FromEmailAddress`` is another address than this mailbox, also give it the right to send as that address with ``Add-RecipientPermission``.
#. Make sure SMTP AUTH is enabled for the mailbox. Microsoft recommends turning it off for the organization and on only for the mailboxes that need it, so it is often off. A tenant with *security defaults* has SMTP AUTH turned off.

   .. code-block:: powershell

      Get-CASMailbox -Identity "no-reply@contoso.com" | Format-List SmtpClientAuthenticationDisabled
      Set-CASMailbox -Identity "no-reply@contoso.com" -SmtpClientAuthenticationDisabled $false

#. Configure Firely Auth, and supply the secret through the environment variable ``FIRELY_AUTH_Email__Smtp__OAuth2__ClientSecret``:

   .. code-block:: json

      "Email": {
        "Type": "Smtp",
        "FromEmailAddress": "no-reply@contoso.com",
        "Smtp": {
          "Server": "smtp.office365.com",
          "Port": 587,
          "SocketOptions": "StartTls",
          "User": "no-reply@contoso.com",
          "AuthenticationMode": "OAuth2ClientCredentials",
          "OAuth2": {
            "TenantId": "<tenant id>",
            "ClientId": "<application id>"
          }
        }
      }

   ``SocketOptions`` must be ``StartTls`` for port 587: without it, ``UseSsl`` selects TLS on connect, which fails on that port. Firely Auth never sends the token over an unencrypted connection, and reports an error instead.

When an email cannot be sent, Firely Auth logs the error, and the user gets an error where the email was part of their request, such as forgot password. Errors you may see:

- ``535 5.7.3 Authentication unsuccessful``: the service principal is not registered in Exchange or has another id, it has no ``FullAccess`` on the mailbox, or SMTP AUTH is off for the mailbox.
- ``550 5.7.30``: Firely Auth still uses ``Password`` against a tenant that no longer accepts a password. Switch to ``OAuth2ClientCredentials``.
- A ``SendAs`` permission error: ``Email:FromEmailAddress`` is another address than the mailbox, and the service principal may not send as it.
- ``AADSTS7000215``: the client secret is wrong or has expired. ``AADSTS700027``: the certificate is not valid, for example expired.

.. _firely_auth_settings_ui:

UI Settings
^^^^^^^^^^^

These settings control the white labelling options for Firely Auth:

.. code-block:: json

  "UISettings": {
    "LoginPageText": "Please login to Firely Auth",
    "OrganizationTitle": "Firely Auth",
    "OrganizationLogoPath": "<firely logo>",
    "OrganizationFavIconPath": "<firely favicon>",
    "LocalLoginOnHomepage": "Show"
  },

- ``LoginPageText``: Here you can put a text that will be displayed on the login page.

- ``OrganizationTitle``: Here you can put a text that will be displayed in the title bar of the browser.

- ``OrganizationLogoPath``: Here you can point to an image file you want to use as logo in the application.

- ``OrganizationFavIconPath``: Here you can point to an image file you want to use as favicon in the browser. Note that the recommended dimensions for favicons is typically 16x16 pixels. For high-resolution screens this is 32x32 pixels. Also see `favicon.io <https://favicon.io/>`_ or the `Real Favicon Generator <https://realfavicongenerator.net/>`_ for more information.

- ``LocalLoginOnHomepage``: How the login page shows the email and password form when a user opens Firely Auth directly, so not from an app. Logins that an app starts are not affected: there the client settings decide, see :ref:`firely_auth_settings_clients`.

  - ``Show`` (default): the form shows next to the external identity providers.
  - ``Hint``: only the external identity providers show. A line at the bottom of the page, *Firely Auth administrator? Administrator login*, shows the form. With the app developer portal enabled, it reads *Administrator or app developer? Log in with your account*.
  - ``Hidden``: only the external identity providers show, with no link to the form. With the app developer portal enabled, the link to create an app developer account is hidden as well: share ``/register/app-developer`` with app developers. When they request an account, Firely Auth tells them to log in at ``/login?local=true``.

  With every value, ``/login?local=true`` shows the form, so administrators can bookmark that address. Without an enabled external identity provider, the form shows as with ``Show``. Firely Auth logs a ``Warning`` at startup when the value is not ``Show`` and ``ExternalIdentityProviders`` has no identity provider, and with ``Hidden`` it logs the address ``/login?local=true``.

  .. note::

    ``Hint`` and ``Hidden`` only change what the login page shows. They do not turn off login with email and password: it keeps working through ``/login?local=true`` and the login API. Use them when patients and other end users log in through an external identity provider and only administrators, and app developers, have a password. If patients log in with a password, keep ``Show``: otherwise they only find the form behind a link meant for administrators, or not at all.

.. _firely_auth_settings_server:

Firely Server
^^^^^^^^^^^^^

Firely Auth hands out SMART on FHIR access tokens to access resources on Firely Server. 
To make Firely Server known to Firely Auth, fill in the ``FhirServer``:

.. code-block:: json

   "FhirServer": {
      "Name": "Firely Server",
      "FHIR_BASE_URL": "http://localhost:4080",
      // "IntrospectionSecret": "<secret>"
   },

- ``Name``: This name serves two purposes:

  - It is used to translate to ``FHIR_BASE_URL`` which will be added to the token as the value of the ``aud`` (audience) claim, if the client requests so. 
    To have it accepted by Firely Server, set its ``SmartAuthorizationOptions:Audience`` setting to the same value as ``FHIR_BASE_URL``.
  - It correlates with the clients allowed to access the token introspection endpoint.

- ``FHIR_BASE_URL``:

  - If an ``aud`` parameter is provided *in the authorize request*, it has to match this url or ``Name``, compared ignoring case. Other API resources registered in Firely Auth are not accepted as the audience of a SMART login.
    E.g. in Postman you can provide this parameter by adding it to the Auth URL, like this: ``{{ids}}/connect/authorize?aud=http://localhost:4080`` 
    See the ``aud`` parameter in `SMART on FHIR authorization request`_

- ``IntrospectionSecret``: When using a :term:`reference token`, Firely Server must verify the token with Firely Auth and the communication needs to be authenticated by providing the name and the secret. This configuration is only needed if at least one :term:`client` is configured to use reference tokens, see :ref:`firely_auth_settings_tokentypes` for the configuration.

.. _firely_auth_settings_representatives:

Authorized representatives
^^^^^^^^^^^^^^^^^^^^^^^^^^

Firely Auth lets a user sign in to an app on behalf of a patient they represent, such as a parent for a child. Firely Server decides who may act for whom, through two custom operations that a Firely Server plugin implements. See :ref:`firely_auth_dar` for the login, the operations and an example plugin, and for the warnings that apply to this beta feature.

.. code-block:: json

  "AuthorizedRepresentatives": {
    "LookupOnLogin": false,
    "RepresentativeRelationshipsScopes": "http://server.fire.ly/auth/scope/representative-relationships",
    "CheckAuthorizedRepresentativeScopes": "http://server.fire.ly/auth/scope/check-authorized-representative system/Patient.rs",
    "CheckAuthorizedRepresentativeTimeout": 5000, // in ms
    "TitleOnLogin": "Who Are You Signing In As?",
    "TitleOwnProfileOnLogin": "Continue as Yourself",
    "TitleAuthorizedProfilesOnLogin": "Continue On Behalf Of ...",
    "RepresentativeTitleOnFail": "No one to act for",
    "RepresentativeMessageOnFail": "Your account is not linked to anyone you can act for at the moment. Please contact the organization that invited you."
  },

- ``LookupOnLogin``: true / false (default ``false``) - Whether a ``Patient`` who signs in through an external identity provider is asked, through ``$representative-relationships`` with the user's ``sub``, whom they act for. A ``Patient`` with a password always signs in as themselves. It does not affect users of the type ``Representative``: they always choose whom they act for. With ``LookupOnLogin`` on, Firely Auth logs an ``Error`` at startup when the CapabilityStatement of Firely Server lacks ``$representative-relationships`` or ``$check-authorized-representative``.
- ``RepresentativeRelationshipsScopes``: The scopes of the token for ``$representative-relationships``.
- ``CheckAuthorizedRepresentativeScopes``: The scopes of the token for ``$check-authorized-representative``, which Firely Auth calls when the user chooses whom to act for and at every refresh of such a token. The default also holds ``system/Patient.rs``, because Firely Server answers an operation for a backend client only when its token carries at least one ``system/`` scope; the operation itself does not need it.
- ``CheckAuthorizedRepresentativeTimeout``: Timeout in milliseconds for each call to Firely Server.
- ``TitleOnLogin``: Title text to display on the page where the user chooses whom to act for.
- ``TitleOwnProfileOnLogin``: Text above the card with which a Patient continues as themselves.
- ``TitleAuthorizedProfilesOnLogin``: Title text to display above the list of patients the user can act for.
- ``RepresentativeTitleOnFail`` and ``RepresentativeMessageOnFail``: Title and message shown to a ``Representative`` who has nobody to act for. The app then gets ``access_denied``.

The settings ``LookupRequestScopes``, ``HelpMessageTitleOnFail`` and ``HelpMessageOnFail`` of the removed Patient-account flow have no effect. While one of them is configured, Firely Auth logs one ``Warning`` at startup naming them. Remove them, see :ref:`firely_auth_dar_migration`.

.. _firely_auth_settings_representativeinvitation:

Representative invitation
^^^^^^^^^^^^^^^^^^^^^^^^^

A representative that is created through the representative API gets an invitation email with a link that signs in at an external identity provider (see :ref:`firely_auth_dar_onboarding`). This section selects that identity provider:

.. code-block:: json

  "RepresentativeInvitation": {
    "IdentityProviderScheme": ""
  },

- ``IdentityProviderScheme``: The ``Scheme`` of the entry in ``ExternalIdentityProviders`` (see :ref:`firely_auth_settings_externalidp`) that the invitation link signs in with. Leave it empty when exactly one external identity provider is configured; that one is used. With several identity providers and no value, or a value that names none of them, no invitation is sent and an error is logged. Firely Auth still starts.

.. _firely_auth_settings_tokentypes:

Token types
^^^^^^^^^^^

Define for each client what type of token it can request. See :ref:`firely_auth_settings_clients` for the configuration of a specific client.

.. _firely_auth_settings_keymanagement:

Key management
^^^^^^^^^^^^^^

.. code-block:: json

  "KeyManagement": {
      "RSA": {
          //"JWK": "<JSON Web Key>", // JSON Web Key of type RSA
          "SupportedAlgorithms": [
              "RS256",
              "RS384",
              "RS512"
          ],
          // "KeySize": 2048 // See https://www.keylength.com/en/compare/
      },
      "EC": {
          //"JWK_ES256": "<JSON Web Key>", // JSON Web Key of type EC with crv P-256
          //"JWK_ES384": "<JSON Web Key>", // JSON Web Key of type EC with crv P-384
          //"JWK_ES512": "<JSON Web Key>", // JSON Web Key of type EC with crv P-521
          "SupportedAlgorithms": [
              "ES256",
              "ES384",
              "ES512"
          ]
      }
  }

Firely Auth can work with multiple signature keys, used to sign access and other tokens. 

- ``RSA``: defines the RSA algorithms that are supported. In the config above all available algorithms are listed.
  Inferno tests require at least RS256 for all Single Patient tests, and for Bulk Data Export a RS384 or higher is needed.

  - ``JWK``: allows to provide a pre-generated JSON Web Key. If this is not provided, Firely Auth will generate a key.
  - ``SupportedAlgorithms``: limit this list to the algorithms that you need in your setup. In the config above all available algorithms are listed. Unknown algorithms, and algorithms the key type cannot sign with (such as an EC algorithm listed under ``RSA``), are ignored.
  - ``KeySize``: the size of RSA key generated by Firely Auth. By default, it is set to 2048.

- ``EC``: defines the EC (Elliptic Curve) algorithms that are supported. Inferno tests for Bulk Data Export require support for EC keys.

  - ``JWK_ES*``: allows to provide a pre-generated JSON Web Key. If this is not provided, Firely Auth will generate a key for each of the supported algorithms. The curve is read from the key's ``crv``, and ``alg`` is optional. The curve for ES512 is ``P-521``.
  - ``SupportedAlgorithms``: limit this list to the algorithms that you need in your setup. In the config above all available algorithms are listed. Unknown algorithms, and algorithms the key type cannot sign with (such as an EC algorithm listed under ``RSA``), are ignored.

Note that a single RSA key can be used for all supported algorithms. However, an EC key is tied to a specific algorithm, therefore you can supply a key for each of the algorithms.

An example of a JWK of type RSA is given below, note that FA expects the JWK to be in a single line without line breaks:

.. code-block:: json

  "JWK": "{'p':'1q7jFmm4ZQh1qW_hfuNmHYaf_7sl16REw2ls8NPY9SKpYiV-3Bx4Vc_woCZFA3c07ARwzRhCr-nnq8EC9p9_EFBxCA-SvAySoA_Xt4e4fyJiFDjLLqRp41Y-WuPzWg4iebjw2nizQ1QiImKPFSpeJb2k0gSJM3qSYEg_a1IYMjE','kty':'RSA','q':'vh232cG5NWodz2V0eVlHXCPUiES7EkvlNO4IxS7x-y3rJVIiHhsHUAveZ2tGZ70sIhLj7hxvh1cOTfDoYNIF-6BUE2tRZ890C3sMSUIJgjOkjfyO8H9QaYa8HH_aQeSgVPU68Ohwvz_uK_fjwOSuKDfJe44osz16VbeOiCStEtk','d':'l3hh6REGUDzsjpPdbFQQ-AKdb-xmv940HoihLcrKFl40Dn4v1hmhcmvp368Q5KjI-8JT0erqGGwGo7eM6uAwfldsfurkoMnaJ42-LWH6lx620eIoBoVQtEd0RpVCusjkL2KBk8V3yyx-EIvfJYmqe-pvgP-FsK4VJSit-k7CPdu6fMZWWapkzGWy0pcuUWMmnxpjxZXYj2S9gOSedwu7jdyyZpQGpMxCL_ytW9zuTzSv-90EmZlg-Tr_hECNSPm09gC3596e29qCp2Um0DdI4Si1Io1toAP6gY9dsa_ZPnaQcF36p-wQz-6-xzwBFSX6vexWQCCdUEqPQrSta4DcAQ','e':'AQAB','use':'enc','qi':'PnkjwEMZj_SkuRgbMpYjNomGP0_DC6wwsGQFwSZ5nlhFeaIxQ4I9qgHM8HYItpxBWK0Nzs8GHwqQXi7ZIu2x3yU4SqPVZ1J9-F9IwLwBOM1gzOcM-s5GpJRVIJI4GXaDQhGO9hrTCF3u2wtFPlS8cFICvg1_C5GnWfmjrM_z3v8','dp':'IFTqYl-9o4monsH4xfFdWakCw7LduiJFMODZxVNCY3i65csb1e57uQC-DoB0-Falo73vdxPmRzQE7fr9hUL0EfLrcvlVcfi6xFxecoeAI7V76-u5veaJA_HjJjEaXz-ttYNC0sRGyycKlP8e6WMeFrT-85o3R4d4MAPxeSo99qE','alg':'RS256','dq':'Gvyu92tHdiydFK6rLPqeZZb0eW-AOqWpYK0Vc6ApW2V2RrL1At8FV7iHlpikwt8Yn7Gcx1UkA8s4zZmP8wZ9MO3eYW9Pe_P33hVWdiO4o9He3wTl6X-5E3G7zDPd8JKaq9SvzDjCoHNbxMQIgX40tqLMqAxS_LaSYg6PXgYOx2k','n':'n264h_0JgtNaI5dSERwtcN4tI3chTfEmLKd8ZE38plZJRS54RYHbRqyrN_yEC2ulf9UsMRHo7GN2T-us28YXN0Iw1o2l_TsWJGlHUrl6oGuuO4GJjtcDXI8umaVSVFFOJytSrxTNcoPviq51fyoij0x0nfHAlazOgrRky0Kohpe8TgoYAI4uKVXcmLlGZCeBXzO2aQqlemYVkrUXc-KZUkqnhIyKOORcEORdneN66UQCBZ9mAmVKo1Mpe_nzuHbLu9Y8TxKcjRckl_secjDjq0n9ZiRHID9s49xNGEXGxFlqjVaRFfoK6qJXlnSUrH_J4TLJCSr_83PTfgcvGSb9iQ'}"
  

An example of a JWK of type EC is given below, again note that FA expects the JWK to be in a single line without line breaks:

.. code-block:: json

  "JWK_ES256": "{'kty':'EC','d':'4XOQhdFyfOcO1xU5aMw9C1xp2y-LR0oUOKdA0RYNDHI','crv':'P-256','kid':'0R1Uwr8frGfVmi21KD9j-rXyxnsNeaRg2P_9LlrOteI','x':'7DJRyu_KtFzzKIQ6sYON6Lso5dk5-ZkRD66qLxvGbzc','y':'mgkWUd-4uZO5VsNSb8S9prp_YB78q6YlaFHXTBu_73U','alg':'ES256'}"

For more background on JSON Web Keys see `RFC 7517 <see https://tools.ietf.org/html/rfc7517>`_.

.. _firely_auth_settings_tokenintro:

Token introspection
^^^^^^^^^^^^^^^^^^^

When using a :term:`reference token`, Firely Server must verify the token with Firely Auth. See :ref:`firely_auth_settings_server`. 
Whether to use reference token or JWT's is configured per client in :ref:`firely_auth_settings_clients`, with the ``AccessTokenType`` setting.

.. _firely_auth_settings_userstore:

User store
^^^^^^^^^^

A :term:`user` must be able to authenticate to Firely Auth before granting permissions to a :term:`client`. 
Therefore we register the users with Firely Auth. Firely Auth supports two types of stores: Sqlite and SQL Server.

The store stores the user information, their encrypted passwords and their claims in the database.
See :ref:`firely_auth_deploy_sqlite` and :ref:`firely_auth_deploy_sql` for details on setting up the database.

.. code-block:: json

  "UserStore": {
      "Type": "Sqlite", // Sqlite | SqlServer
      "PasswordHashIterations": 600000,
      "LogSqlQueryParameterValues": false,
      "Sqlite": {
          "ConnectionString": "<connection string here>"
      },
      "SqlServer": {
          "ConnectionString": "<connection string here>"
      }
  },

- ``Type``: select the type of store to use
- ``PasswordHashIterations``: number of password hash iterations to prevent brute force attacks. Default 600000. Sync this value when using Firely Auth Management App :ref:`firely_auth_mgmt`.
- ``LogSqlQueryParameterValues``: when you configured logging of executed queries, the parameter values that are sent to the database are hidden by default. By putting this setting to ``true``, the values will be unhidden and visible in the logs. This might expose sensitive data. You will have to change the ``Serilog->MinimumLevel->Default`` and ``Serilog->MinimumLevel->Override->Microsoft`` log settings to ``Information``. 
- ``Sqlite``: settings for the Sqlite store

  - ``ConnectionString``: connection string to the SQL Server database where the users are to be stored.

- ``SqlServer``: settings for the SQL Server store

  - ``ConnectionString``: connection string to the SQL Server database where the users are to be stored. This database and the schema therein must be created beforehand with a script when you use a database account with limited permissions. 

.. _firely_auth_settings_clients:

Clients
^^^^^^^

The ``ClientRegistration`` is used to register the :term:`clients <client>` that are allowed to request access tokens from Firely Auth.

.. note::

    ``ClientRegistration`` is only used for the initial load of Firely Auth, when starting for the first time with a new database. The clients are imported all together or not at all: when one of them is invalid or fails to import, no client is imported, the errors are logged, and the import is tried again at the next start. For every further change required to the registered clients, please use the User Interface :ref:`firely_auth_settings_ui` or  the API’s that are specified in the swagger documentation which you can find at: https://localhost:5001/swagger/ (or replace localhost with the url of your Firely Auth installation). These interfaces will then allow client updates without needing to restart Firely Auth.

.. code-block:: json

  "ClientRegistration": {
      "AllowedClients": [
          {
              "ClientId": "Jv3nZkaxN36ucP33",
              "ClientName": "Postman",
              "ClientType": "StandaloneApp",
              "Description": "Postman API testing tool",
              "Enabled": true,
              "RequireConsent": true,
              "RedirectUris": ["https://www.getpostman.com/oauth2/callback", "https://oauth.pstmn.io/v1/callback", "https://oauth.pstmn.io/v1/browser-callback"],
              "ClientSecrets": [{"SecretType": "SharedSecret", "Secret": "re4&ih)+HQu~w"}], // SharedSecret, JWK
              "AllowedGrantTypes": ["authorization_code"],
              "AllowedSmartLegacyActions": [],
              "AllowedSmartActions": ["c", "r", "u", "d", "s"],
              "AllowedSmartSubjects": [ "patient", "user", "system"],
              "AllowedResourceTypes": ["Patient", "Observation", "Claim"],
              "AllowedOperationScopes": ["<string>"],
              "ShowFineGrainedScopes": false,            
              "AlwaysIncludeUserClaimsInIdToken": true,
              "RequirePkce": false,             
              "AllowOfflineAccess": false,
              "AllowOnlineAccess": false,
              "AllowFirelySpecialScopes": true,
              "RequireClientSecret": true,
              "AccessTokenLifetime": "01:00:00", // [ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws]
              "RefreshTokenLifetime": "90", // [ws][-]{ d | [d.]hh:mm[:ss[.ff]] }[ws]
              "ConsentLifetime": "365",
              "AccessTokenType": "Jwt",
              "EnableLegacyFhirContext": false,
              "ClientClaims": [
                {
                  "Name": "ClaimName",
                  "Value": "ClaimValue"
                }
              ],
              "ClientClaimPrefix": "",
              "AlwaysSendClientClaims": false,
              "Require2fa": false,
              "AllowManagementApiAccess": false,
              "EnableLocalLogin": false, 
              "EnableExternalLogin": false, 
              "IdentityProviderRestrictions": [ "OpenIdConnect-SAMPLE" ]
          }
      ]
  }

You register a :term:`client` in the ``AllowedClients`` array. For each client you can configure these settings:

- ``ClientId``: string: unique identifier for this client. It should be known to the client as well. ``Firely-Auth-Internal-FhirLookup`` (in any casing) is reserved: Firely Auth uses it for the tokens it issues to itself for its calls to Firely Server, so a client cannot have this client id. A client with this client id fails validation, in the settings as well as in the admin UI and the management API.
- ``ClientName``: string: human readable name for the client, it is shown on the consent page
- ``ClientType``: string: ``ClientType`` specifies the type of OAuth2 client: ``"BackendService"`` (system-only ``client_credentials``), ``"ManagementApi"`` (``client_credentials`` with ``AllowManagementApiAccess``), ``"StandaloneApp"`` (``authorization_code``), ``"AdminApp"`` (an app that only users in the Admin role can log in to, such as the Firely Metrics Dashboard) or ``"CdsHooks"`` (a CDS Hooks client, see :ref:`firely_auth_settings_cdshooks`), and helps optimize UI validation during client registration by enforcing different constraints on the workflow. Only a ``ManagementApi`` client gets the management API scope in its tokens.
- ``AdminAppScope``: string, ``AdminApp`` clients only, required: the scope the app requests, an absolute ``http`` or ``https`` URI of its own, for example ``http://server.fire.ly/metrics/scope/dashboard`` for the Firely Metrics Dashboard. The ``ClientId`` of an admin app is the audience (``aud``) of its tokens and cannot be changed afterwards. An admin app client without a valid scope is refused tokens; the admin UI marks it as *Needs update*, and Firely Auth logs a warning naming it at startup.
- ``AdminAppIncludeRoleClaim``: true / false, ``AdminApp`` clients only: whether the app's tokens carry the user's roles. The default is ``false``.

  Admin apps are registered as ``AdminApp`` clients, in the admin UI, with the admin API or here, and can log in as soon as the client is saved. An ``AdminApps`` setting is ignored; remove it from ``appsettings.instance.json`` and register each admin app as an ``AdminApp`` client.
- ``JwtIssuer``: string, ``CdsHooks`` clients only: the ``iss`` claim of the JWTs the client presents, an absolute URI. See :ref:`firely_auth_settings_cdshooks`.
- ``Description``: string:  human readable description of the client
- ``Enabled``: true / false: simple switch to enable or disable a client (instead of removing it from the list)
- ``RequireConsent``: true / false: when true, Firely Auth will show the user a page for consent to granting the requested scopes to the client, otherwise all requested and valid scopes will be granted automatically.
- ``RedirectUris``: array of strings: url(s) on which Firely Auth will send the authorization code and access token. The client can specify one of the preregistered urls for a specific request.
- ``ClientSecrets``: secrets can be of type ``SharedSecret`` or ``JWK``. You can have multiple of each, so you can accept two secrets for a short period of time to support key rotation and an update window for the client. The ``ClientSecrets`` section is ignored if ``RequireClientSecret`` is set to ``false``.

  - SharedSecret: ``{"SecretType": "SharedSecret", "Secret": "<a secret string shared with the client>"}`` - this can be used for either :term:`client credentials` or :term:`authorization code flow`, but only with a :term:`confidential client`.
  - JWK: ``{"SecretType": "JWK", "SecretUrl": "<JWKS url>"}`` - where the JWKS url hosts a JSON Web Key Set that can be retrieved by Firely Auth, see also :term:`JWK`.
  - JWK: ``{"SecretType": "JWK", "Secret": "<JWK>"}`` - where JWK is the contents of a :term:`JWK`. Use this if the client cannot host a url with a JWKS. 
    Use one entry for each key in the keyset. Note that the JWK json structure is embedded in a string, so you need to escape the quotes within the JWK.
    The url option above is recommended. 

  The keys fetched from a JWKS URL are stored as one secret holding the whole JWKS document, so the admin UI and the client API show one secret for a JWKS URL.

  A client has one key source: either one JWKS URL, or its inline JWKs together. A second JWKS URL, the same JWKS URL twice, or a JWKS URL next to inline JWKs is refused with a validation error, in the admin UI, the client API and the ``ClientRegistration`` import. Shared secrets are not key sources and are not limited. A stored client with more than one key source keeps working and can still be saved or reduced to one key source, but cannot add another one, or change its client type until it has one. Firely Auth names such clients in one warning at startup.

- ``AllowedGrantTypes``: array of either or both ``"client_credentials"`` and ``"authorization_code"``, referring to :term:`client credentials` and :term:`authorization code flow`. Use ``client credentials`` only for a :term:`confidential client`.
- ``AllowedSmartLegacyActions``: Firely Auth can also still support SMART on FHIR v1, where the actions are ``read`` and ``write``.
- ``AllowedSmartActions``: Actions on resources that can be granted in SMART on FHIR v2: ``c``, ``r``, ``u``, ``d`` and/or ``s``, see `SMART on FHIR V2 scopes`_
- ``AllowedSmartSubjects``: Categories of 'subjects' to which resource actions can be granted. Can be ``system``, ``user`` and/or ``patient``
- ``AllowedResourceTypes``: The client can only request SMART scopes for these resource types. To allow all resource types, do not use ``["*"]"`` but just leave the array empty.
- ``AllowedOperationScopes``: For restricting clients in their use of custom operation that the server supports. The value should be the canonical of the operation. For example, if the server supports the operation ``$export`` and the client is allowed the use of this operation, the value should be ``"http://hl7.org/fhir/uv/bulkdata/OperationDefinition/export"``. This will allow the client to request a token with the scope ``http://hl7.org/fhir/uv/bulkdata/OperationDefinition/export``. To allow all scopes just leave the array empty. Note that this functionality only works if Firely Auth is connected to Firely Server v6.x or higher. In Firely Server v5.x or earlier versions support for this functionality is not implemented.
- ``ShowFineGrainedScopes``: true / false - Whether when giving consent for the ``Condition`` or ``Observation`` resources, the UI will provide the user the option to restrict the consent to specific categories within that resource. This will only work when US Core is enabled on the Firely Server, and is only shown to Patient users. For ``Condition`` these will be: ``Encounter Diagnosis``, ``Problem List``, and ``Health Concern``, for ``Observation`` these will be: ``Clinical Test``, ``Laboratory``, ``Social History``, ``SDOH``, ``Survey``, and ``Vital Signs``.
- ``AlwaysIncludeUserClaimsInIdToken``: true / false: When requesting both an id token and access token, should the user claims always be added to the id token instead of requiring the client to use the userinfo endpoint. Default is false
- ``Require PKCE``: true / false - see :term:`PKCE`. true is recommended for a :term:`public client` and can offer an extra layer of security for :term:`confidential client`.
- ``AllowOfflineAccess``: true / false - Whether app can request the ``offline_access`` scope, for a refresh token that keeps working after the user has logged out, see `SMART on FHIR refresh tokens`_
- ``AllowOnlineAccess``: true / false - Whether app can request the ``online_access`` scope, for a refresh token that only works while the user's Firely Auth session exists, see `SMART on FHIR refresh tokens`_. The token is revoked when the user logs out or the session expires (see ``AuthenticationCookieExpiration`` in :ref:`firely_auth_settings_account`). Using it does not extend the session. ``AllowOfflineAccess`` is not needed for this. When ``online_access`` and ``offline_access`` are requested together, the refresh token is not tied to the session. A user is offline if he is logged out of Firely Auth, either manually or by expiration
- ``AllowFirelySpecialScopes``: true / false - Allow app to request scopes for Firely Server specific operations. Currently just 'http://server.fire.ly/auth/scope/erase-operation'
- ``RequireClientSecret``: true / false - A :term:`public client` cannot hold a secret, and then this can be set to ``false``. Then the ``ClientSecrets`` section is ignored. See also the note below.
- ``AccessTokenLifetime``: How long should an :term:`access token` be valid for a client? The value is specified as HH:mm:ss and must be greater 00:00:00. A single integer is interpreted as days. NOTE: To account for clock skew, Firely Server adds a 5 minute grace period to the token lifetime by default when validating JWTs. Reference tokens are evaluated without taking any clock skew into account. 
- ``RefreshTokenLifetime``: If the client is allowed to use a :term:`refresh token`, how long should it be valid? The value is in days. You can also use HH:mm:ss for lower values.
- ``AccessTokenLifetime``: Similar to the refresh token lifetime, for setting the validity of the :term:`access token`. The value is in days. You can also use HH:mm:ss for lower values.
- ``ConsentLifetime`` : This is an optional setting which can specify a period after which the users consent will be revoked. The value is in days. You can also use HH:mm:ss for lower values. When a user who chose to remember their consent for an app later consents to more scopes, the new decision is merged into the remembered one: scopes that were not asked for keep their earlier decision, and scopes that were asked for take the latest answer. Remembering a new decision renews the lifetime of the whole remembered consent; answering "Prompt me again next time" keeps its earlier expiration.
- ``AccessTokenType``: ``Jwt`` or ``Reference``. ``Jwt`` means that this client will get self-contained Json Web Tokens. ``Reference`` means that this client will get reference tokens, that refer to the actual token kept in memory by Firely Auth. For more background see :term:`reference token`.
- ``EnableLegacyFhirContext``: true / false - Whether to use the new syntax of ``fhirContext`` defined in `SMART on FHIR v2.1.0 <https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html#fhir-context>`_. Default is false, when set to true the old syntax of ``fhirContext`` defined in `SMART on FHIR v2.0.0 <https://hl7.org/fhir/smart-app-launch/STU2/scopes-and-launch-context.html#fhircontext>`_ is used.
- ``ClientClaims``: Enable a client to add static custom claims in the client credential flow. The claim types ``role``, ``sub``, ``scope``, ``client_id``, ``amr``, ``idp``, ``aud``, ``iss``, ``auth_time`` and ``fineGrainedScope`` are reserved: the client API refuses them, and such stored claims are left out of access tokens, with a warning in the log. For a ``ManagementApi`` client, the reserved claim types are also left out of its tokens.

  - ``Name``: name of the claim
  - ``Value``: the value of the claim

- ``ClientClaimPrefix``: Add custom defined prefix to the name of all custom client claims. Works together with the setting ``ClientClaims``. 
- ``AlwaysSendClientClaims``: Add the claims defined in ``ClientClaims`` regardless of the OAuth 2.0 flow used by a client (e.g. even if a authorization_code flow is used)
- ``Require2fa``: true / false - Whether users are obliged to set up Multi Factor Authentication before they can use their account to get a token.
- ``AllowManagementApiAccess``: Allows this client to use the :ref:`firely_auth_mgmt`
- ``AllowRepresentativeApiAccess``: true / false, ``BackendService`` clients only: allows this client to request the scope ``http://server.fire.ly/auth/scope/representative`` for the representative API, see :ref:`firely_auth_dar_onboarding`. The default is ``false``.
- ``EnableLocalLogin``: true / false - Enables/disables the possibility to use the builtin login mechanism. If disabled the user can only use an external identity provider to log in.
- ``EnableExternalLogin``: true / false - Enables/disables the possibility to use external identity providers to log in with.
- ``IdentityProviderRestrictions``: Optional, a list of ``Schemes`` of configured external identity providers which this client can use to login with. If not provided, all configured external identity providers will be available.

.. note::

    Please follow the principle of least privilege to register a SMART Backend Service client, especially when the settings ``ClientClaims`` and ``ClientClaimPrefix`` are used.

.. _firely_auth_settings_cdshooks:

CDS Hooks clients
^^^^^^^^^^^^^^^^^

Firely Server can require the clinical systems that call its CDS Hooks services to authenticate with a JWT they sign themselves, as described in *Trusting CDS Clients* in the `CDS Hooks specification <https://cds-hooks.hl7.org/>`_. Firely Server does not validate such a JWT itself, but sends it to Firely Auth, at ``POST /connect/cdsIntrospect`` (see :ref:`firely_auth_endpoints_cdsintrospect`). So every system that calls CDS Hooks services on Firely Server must be registered in Firely Auth as a client of the type ``CdsHooks``. Only admins can register this type; it is not offered to app developers.

A CDS Hooks client never requests a token from Firely Auth, so it holds no scopes, redirect URIs, login, consent or token settings. It has:

- ``JwtIssuer``: the ``iss`` claim of the JWTs it presents, an absolute URI. Several clients may share an issuer, for example when a third-party identity provider signs the JWTs for them.
- One key source in ``ClientSecrets``: one or more inline JWKs, or one JWKS URL from which Firely Auth fetches and refreshes the keys. Shared secrets are not allowed. Each key must have its own ``kid`` and be usable with ``RS384``, ``ES384``, ``RS512`` or ``ES512``: an RSA key of at least 2048 bits, or an EC key on curve P-384 or P-521. A JWK Set pasted as one inline secret is refused. To rotate an inline key, add the new key, and remove the old one once the client signs with the new key. A JWKS URL is easier when the client rotates its keys often.
- ``AllowedGrantTypes``: only ``cds_client_assertion``, which marks the client type, and ``RequireClientSecret`` set to ``true``.

A CDS Hooks client can only be registered when ``FhirServer:IntrospectionSecret`` is set (see :ref:`firely_auth_settings_server`), because Firely Server authenticates with it when it asks Firely Auth to verify a JWT. Without it, the admin UI and the client API refuse the client, and a ``ClientRegistration`` import that contains one imports no client at all.

Before you register the client, ask its vendor for the ``iss`` value of its JWTs and for its JWKS URL or public JWK.

Registering a CDS Hooks client in the admin UI
""""""""""""""""""""""""""""""""""""""""""""""

#. Log in to Firely Auth as an admin and open *Client Management*.
#. Add a client, and fill in the *Client Name*, the *Client Id* and optionally a *Description*.
#. Choose the client type *CDS Hooks*. The form then hides the settings that do not apply, and sets the grant type to ``cds_client_assertion`` and *Require Client Secret* to on.
#. In the *Client Secret* section, add the key source:

   - for a JWKS URL, add one secret of the type *JWK (JWKS url)* and enter the URL, or
   - for inline keys, add a secret of the type *JWK* for each key and paste the public JWK as a JSON object.

#. Enter the *JWT Issuer*.
#. Save the client.

Firely Auth checks the keys when you save. When a JWKS URL cannot be fetched or contains no usable key, the client is not saved and the form shows why. Changing an existing client to the type *CDS Hooks* resets the settings that do not apply to their defaults.

Registering a CDS Hooks client through the client API
"""""""""""""""""""""""""""""""""""""""""""""""""""""

A management client (see :ref:`firely_auth_mgmt`) can register a CDS Hooks client with the client API:

.. code-block:: HTTP

  POST <base-url>/api/external/client HTTP/1.1
  Authorization: Bearer <management API token>
  Content-Type: application/json

  {
    "clientId": "ehr-cds-client",
    "clientName": "EHR",
    "description": "CDS Hooks client of the EHR",
    "clientType": "CdsHooks",
    "jwtIssuer": "https://ehr.example.org",
    "enabled": true,
    "requireClientSecret": true,
    "allowedGrantTypes": [ "cds_client_assertion" ],
    "clientSecrets": [
      { "secretType": "JWK", "secretUrl": "https://ehr.example.org/.well-known/jwks.json" }
    ]
  }

For a single key, give the JWK as a string in ``secret`` instead of ``secretUrl``. A request that breaks one of the rules above is answered with ``400 Bad Request`` and the reason.

Registering a CDS Hooks client in the settings
""""""""""""""""""""""""""""""""""""""""""""""

Like any client, a CDS Hooks client can also be listed in ``ClientRegistration:AllowedClients`` (see :ref:`firely_auth_settings_clients`), which is only read when Firely Auth starts and its database holds no clients:

.. code-block:: json

  {
    "ClientId": "ehr-cds-client",
    "ClientName": "EHR",
    "ClientType": "CdsHooks",
    "JwtIssuer": "https://ehr.example.org",
    "Enabled": true,
    "RequireClientSecret": true,
    "AllowedGrantTypes": [ "cds_client_assertion" ],
    "ClientSecrets": [ { "SecretType": "JWK", "SecretUrl": "https://ehr.example.org/.well-known/jwks.json" } ]
  }

Settings for verifying CDS Hooks JWTs
"""""""""""""""""""""""""""""""""""""

Two configuration sections control how these JWTs and keys are handled. Set them in ``appsettings.instance.json``:

.. code-block:: json

  "CdsHooks": {
    "MaxTokenLifetime": "00:05:00"
  },
  "Jwks": {
    "RefreshInterval": "00:01:00",
    "RefreshTimeout": "00:00:15"
  },

- ``CdsHooks:MaxTokenLifetime``: the longest accepted ``exp - iat`` of a CDS Hooks client JWT. A longer lifetime widens the replay window; configuring more than the recommended five minutes logs a warning at startup.
- ``Jwks:RefreshInterval``: the minimum time between two successful refreshes of a client's keys from its JWKS URL, for any client type that uses one. After a failed fetch the next attempt follows after one eighth of this interval, doubling per consecutive failure. It is also the minimum lifetime of fetched keys: keys of a JWKS served with a shorter ``Cache-Control: max-age``, such as ``max-age=0``, are refreshed at the first use after this interval.
- ``Jwks:RefreshTimeout``: the total time one refresh may spend fetching a client's JWKS URLs. Running out of it counts as a failed refresh.

Both intervals must be positive.

Firely Auth checks the signature of the JWT, that it belongs to an enabled registration, and its time claims. It does not check ``aud``, because only Firely Server knows the URL of its CDS Service, so the audience check on the Firely Server side is essential. A verified JWT costs two ``Debug`` lines in the log (``Firely.Auth.SOF`` is at ``Debug`` in the default log settings), and a rejected one logs a ``Warning`` with the reason. Raise ``Firely.Auth.SOF`` to ``Warning`` in ``logsettings.instance.json`` to drop the ``Debug`` lines. The JWT itself, its other claims and key material are never logged.

.. _firely_auth_settings_resource_grouping:

Resource Grouping for Allowed Resources
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: json

  	"ResourceTypeGrouping": {
		  "ShowPatientCompartmentGroup": true, // wether to show the patient compartment resources types as a group or not
		  "ShowUsCoreGroup": true, // wether to show the Us Core (if available) resources types as a group or not
		  "CustomGroups": [ // defining custom groups is possible
		    {
		      "Name": "CustomGroup1", // the name of the custom group
		      "ResourceTypes": [ // the resource types to show in this custom group
		        "Patient",
		        "Observation"
		      ]
		    }
		  ]
		}

The ResourceTypeGrouping configuration allows for organizing and selecting resource types as allowed resources in a structured manner. 
This setting provides flexibility in categorizing resources based on predefined groups or custom-defined groups, enhancing the workflow of defining which resources a client is allowed to access.

- ``ShowPatientCompartmentGroup``: true / false - Whether to show the patient compartment resource types as a group or not.

- ``ShowUsCoreGroup``: true / false - Whether to show the US Core (if available) resource types as a group or not.

- ``CustomGroups``: Allows the definition of custom groups.
 
  - ``Name``: The name of the custom group.
  - ``ResourceTypes``: A list of resource types to include in this custom group.

.. note::
  If a custom group consists entirely of resources that are all present in one of the predefined groups, and these groups are enabled, the custom group will automatically become enabled as well.

.. _firely_auth_settings_externalidp:

External identity providers
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: json

  "ExternalIdentityProviders": {
		"IdentityProvider": [
			{
			"LogoutMethod": "LocalOnly", // <LocalOnly> logout of Firely Auth only | <SingleSignout> also logout of external provider
			"Scheme": "OpenIdConnect-SAMPLE", // generate a unique name for each Identity Provider
			"Authority": "<url to external OpenId Connect endpoint>",
			"DisplayName": "Login via SSO - <Name of IdentityProvider>",
			"ClientId": "ClientId for Firely Auth, pre-registered with external service",
			"ClientSecret": "secret for clientId",
      "Scope": "openid profile email",
			"ResponseType": "id_token", // id_token | code
      "IdTokenRequiresDecryption": false,
      "IdTokenDecryptionKey": "<JWK as a string>",
			"AllowAutoProvision": true,
			"AutoProvisionFromSecurityGroup": ["<Security Group>"],
			"UserClaimsFromIdToken": [{
				"Key": "<key of claim to copy>",
				"CopyAs": "<optional name if claim to be renamed>"
			}],
			"FhirUserLookupClaimsMapping": [{
				"SearchParameterName": "<code>",
				"SearchParameterValueTemplate": "{NumericalIndexForClaim}",
			  "CopySearchParameterValuesFromClaims": []
			}]
			}
		]
	}

- ``LogoutMethod``: Allows the user to automatically logout of the federated identity provider if the user logs out of Firely Auth. By default the user will only be logged out locally.
- ``Scheme``: Name of the federated identity provider. Each identity provider must have a unique scheme.
- ``Authority``: Url of the external identity provider.
- ``DisplayName``: Name that will be displayed in the UI of Firely Auth for users to select which identity provider to use if multiple are configured or if a local login is enabled as well.
- ``ClientId``: ClientId of Firely Auth that will be used in the implicit token flow in order to retrieve an id token from the external identity provider.
- ``ClientSecret``: ClientSecret of Firely Auth that will be used in the implicit token flow in order to retrieve an id token from the external identity provider.
- ``Scope``: Space-separated list of scopes to request from the external identity provider during authentication. Common scopes include ``openid`` (required for OpenID Connect), ``profile`` (for basic user profile information), and ``email``. You can include additional scopes supported by the identity provider if your application requires them. The chosen scopes determine which claims are available in the ID token or via the UserInfo endpoint.
- ``ResponseType``: The OpenID Connect/OAuth 2.0 response type to be used when requesting authentication. Supported values are:
  
  - ``id_token`` – Requests an ID token directly from the authorization endpoint (implicit flow).
  - ``code`` – Requests an authorization code which is later exchanged for tokens (authorization code flow).
- ``IdTokenRequiresDecryption``: true / false - Indicates whether the ID token received from the external identity provider is encrypted and requires decryption. The default is ``false``.
- ``IdTokenDecryptionKey``: string - The RSA private key for decrypting the ID token, as a JSON Web Key (JWK) in a string. It is required when ``IdTokenRequiresDecryption`` is ``true``. Generate the key pair outside Firely Auth and give the identity provider the corresponding public certificate (ID.me, for example, asks for a Base64 X.509 certificate with a 2048-bit RSA key, see the `ID.me documentation <https://docs.id.me/guides/open-id-connect/configuration>`_). The value is a string, not a JSON object: in a JSON settings file the quotes of the JWK must be escaped, which you avoid by setting it with the environment variable ``FIRELY_AUTH_ExternalIdentityProviders__IdentityProvider__<n>__IdTokenDecryptionKey`` (see :ref:`environment variables for lists <firely_auth_settings_envvar_arrays>`). Firely Auth does not start when the value is not a valid JWK; that check only reports the scheme of the identity provider when ``AllowAutoProvision`` is ``true``. The value is not written to the configuration log.
-	``AllowAutoProvision``: true / false - If true, Firely Auth will automatically create a user in its own database if the user logs in with an external identity provider for the first time. The user will be created with the claims that are provided by the external identity provider. Note that either the ``UserClaimsFromIdToken`` or ``FhirUserLookupClaimsMapping`` setting may be necessary to map a custom user claim from the identity provider to the required ``fhirUser`` claim. A request to Firely Server will attempt to match the user to a ``Patient`` or ``Practitioner`` resource and, if found, the respective resource ID will be used as the ``fhirUser`` claim. 
- ``AutoProvisionFromSecurityGroup``: When ``AllowAutoProvision`` is true, this setting allows you to specify a security group that the user must be a member of in order to be automatically provisioned. If the user is not a member of this group, the user will not be automatically provisioned.
- ``UserClaimsFromIdToken``: This setting allows you to map the claims from the token that is received from the external identity provider to the claims that are stored in the Firely Auth database. The key is the claim that is received from the external identity provider. This key can be copied as a value that is recognized by Firely Auth. For intance, Azure is able to provide ``fhirUser`` claim to the token, but will prefix this claim with ``extn.``. The CopyAs field can be used to remove this prefix, so that Firely Auth is able to recognize the ``fhirUser`` claim. Map at most one claim to ``fhirUser`` (by its ``CopyAs``, or by its ``Key`` when it has no ``CopyAs``): Firely Auth does not start when an identity provider maps more than one. The claim types ``role``, ``sub``, ``scope``, ``client_id``, ``amr``, ``idp``, ``aud``, ``iss``, ``auth_time`` and ``fineGrainedScope`` are reserved and are not copied from the identity provider.
- ``FhirUserLookupClaimsMapping``: As an alternative for retrieving the ``fhirUser`` Claim from the ``UserClaimsFromIdToken`` setting, ``FhirUserLookupClaimsMapping`` allows you to use the claims from the ID token to search for a users respective resource in Firely Server. This can either be a Patient resource or a Practitioner recource. Firely Auth will then use the id of this resource to derive the ``fhirUser`` claim of the user upon SSO auto-provisioning. Multiple mappings can be provided. Each search parameter will be combined using a logical  AND while searching for the ``fhirUser`` resource. The ``fhirUser`` is only derived if there is an unambiguous match in Firely Server.
- ``SearchParameterName``: The search parameter that will be used to search for the user in Firely Server. This can be any search parameter that can be used to query ``Patient`` or ``Practitioner`` resources. This search parameter will be used on a system-level search against Firely Server.
- ``SearchParameterValueTemplate``: The template that will be used to construct the value that will be used to search for the user in Firely Server. The template can contain placeholders that will be replaced by the values of the claims from the ID token. The placeholders should be in the format ``{NumericalIndexForClaim}``. The numerical index is the index of the claim in the array of claims that are provided by the external identity provider. The index starts at 0.
- ``CopySearchParameterValuesFromClaims``: This setting allows you to copy the values of the claims from the ID token to the template that is used to construct the value that will be used to search for the user in Firely Server. The values of the claims will be copied in the order that they are provided in the array. The values will be copied to the placeholders in the template that are in the format ``{NumericalIndexForClaim}``.

.. _firely_auth_settings_allowedorigins:

AllowedOrigins
^^^^^^^^^^^^^^

By default CORS is enabled for all origins communicating over https. To adjust this, change the allowed origins in the ``AllowedOrigins`` setting.
Wildcards can be used, for example to allow all ports: ``"https://localhost:*"``, or to allow all subdomains ``"https://*.fire.ly"``.

.. _firely_auth_settings_userprofileclaims:

UserProfileClaims
^^^^^^^^^^^^^^^^^

This section lists the OpenID Connect profile claims that Firely Auth builds from the user's own fields:

.. code-block:: json

  "UserProfileClaims": {
    "name": true,
    "preferred_username": false
  },

- ``name``: the user's full name. ``true`` by default.
- ``preferred_username``: the username. ``false`` by default.

When a client is granted the ``openid profile`` scopes, the userinfo endpoint (``/connect/userinfo``) returns the enabled claims. The id_token contains them only when the client has ``AlwaysIncludeUserClaimsInIdToken`` enabled. These claims are never added to the access token, and are not issued without the ``profile`` scope or when the user's field is empty. A custom user claim of the same type takes precedence and is not duplicated, and is still issued when the claim is set to ``false`` here. The ``fhirUser`` and ``role`` claims are not affected.

While ``preferred_username`` is ``false``, ``name`` is not issued for a local admin whose full name is just their email address or username, as is the case for admins created through the admin setup. Give those admins a real full name to have it issued. An unsupported claim in this section stops Firely Auth at startup. Changes take effect after a restart.

.. _firely_auth_settings_appdeveloperportal:

AppDeveloperPortal
^^^^^^^^^^^^^^^^^^

The ``AppDeveloperPortal`` section controls the self-service portal that allows external application developers to request user accounts and OAuth2 client registrations. For a full description of the feature, see :ref:`firely_auth_app_developer`.

.. code-block:: json

  "AppDeveloperPortal": {
    "Enabled": false,
    "Fields": {
      "CompanyName": "Required",
      "CompanyId": "Optional",
      "CompanyBusinessAddress": "Optional",
      "CompanyWebsite": "Required",
      "Reason": "Optional"
    }
  }

- ``Enabled``: Set to ``true`` to activate the App Developer Portal. Default is ``false``.
- ``Fields``: Controls which company-related fields are shown on the registration form and whether each field is ``Required``, ``Optional``, or ``Disabled``.

  - ``CompanyName``: The legal name of the developer's company.
  - ``CompanyId``: A company registration or identification number.
  - ``CompanyBusinessAddress``: The company's registered business address.
  - ``CompanyWebsite``: The company's website URL. When set to ``Required`` or ``Optional`` and a value is provided, Firely Auth validates that the email domain of the requesting user matches the company website domain.
  - ``Reason``: A free-text field for the developer to explain why they are requesting access.

.. _firely_auth_settings_disclaimers:

Disclaimer Registration
^^^^^^^^^^^^^^^^^^^^^^^

Firely Auth can render custom disclaimers that will be shown to the user to collect user consent for custom policies (e.g. terms of service or privacy policies).
These policies will be presented in the UI after the user has been authenticated after a login, but still before a token is issued. Agreeing to all disclaimers is mandatory.

.. code-block:: json

  	"DisclaimerRegistration": {
      "Disclaimers": [
        {
        	"Id" : "<string>", // some id that will not change for this disclaimer
        	"Template": "<path to .liquid template for this disclaimer>",
        	"Description": "<string>" // the text that will be shown next to the checkbox
        	"TemplateProperties":{ // this is a dictionary of additional properties that will be provided to the template
        		"propertyName":"propertyValue",
        		"propertyName2":"propertyValue2"
        	},
          "ShowDisclaimerFor": {
				  "EveryLogin": false, // if true then the disclaimer is shown on each login, there is a grace period here where the consent is temporary stored
				  "Clients": [ "<ClientId>" ], // if set then this disclaimer will only be shown for the specified clients
				  }
        }
      ]
	  }

Each disclaimer needs to be uniquely identifable. Please ensure that all an id is provided to all disclaimers. We recommend assigning an UUID here.
The content of a disclaimer is user-defined and can be expressed in a `liquid template <https://github.com/Shopify/liquid>`_.
For each disclaimer a checkbox is rendered in the UI by Firely Auth on the disclaimer page. A description shown next the checkbox can be defined for each disclaimer.
Firely Auth will automatically fill out placeholders defined in the liquid template based on static properties defined as ``TemplateProperties``.

For versioning, the ``Id`` property can be used, like using ``GeneralTermsV1`` and then changing it to ``GeneralTermsV2`` if needed.
After doing a change like this, the system will ask for agreement to ``GeneralTermsV2`` upon next login that requires this disclaimers consent.
The consent for the previous disclaimer will stay in the database for future reference.

See the ``Data\DisclaimerTemplates`` folder in the Firely Auth disribution for an example disclaimer template.

.. _firely_auth_settings_launchcontext:

EHR and standalone launch context settings
------------------------------------------
To enable supporting launch scopes, the server must be configured with launch context settings. 
These settings contain the username and password that have to be used as basic authentication data when calling the EHR launch endpoint, and will configure what gets displayed when the user logs in to choose resources to use as context.

.. code-block:: json

  "LaunchContextRegistration": {
    "EHRLaunchUsername": "launchUsername", // The username used for authentication when calling the EHR launch endpoint
    "EHRLaunchSecret": "launchSecret", // The secret used for authentication when calling the EHR launch endpoint
    "Resources": [
      {
        "ResourceType": "Patient",
        "Columns": [
          {
            "ColumnName": "Given",
            "Fhirpath": "name.given"
          },
          {
            "ColumnName": "Family",
            "Fhirpath": "name.family"
          },
          {
            "ColumnName": "Gender",
            "Fhirpath": "gender"
          },
          {
            "ColumnName": "Birthdate",
            "Fhirpath": "birthDate"
          }
          // There is a maximum of 4 items to display
        ]
      },
      {
        "ResourceType": "Observation",
        "Columns": [
          {
            "ColumnName": "Id",
            "Fhirpath": "id"
          },
          {
            "ColumnName": "Date",
            "Fhirpath": "effectiveDateTime"
          }
        ]
      }
      //,{
      //	"ResourceType": "Encounter",
      //	...
      //}
    ]
  },

Per resource type you can configure a maximum of 4 properties of that resource type that will get shown in the UI. 
The UI will only show resource types that are not provided by a call to the EHR launch endpoint (:ref:`firely_auth_endpoints_launchcontext`).
When a ``launch`` or ``launch/patient``, or a ``patient/xxxx.yyy`` scope is requested, and a patient logs in, the patient context will automatically be added based on the ``fhirUser`` claim of the user. This will not happen when you log in as practitioner.

A launch context, whether registered by an EHR through the :ref:`firely_auth_endpoints_launchcontext` or chosen by the user in a standalone launch, belongs to the authorization of the app it was requested for. It is kept for five minutes, is used only by that app's token, and is removed when that token is issued. A user's sign-ins to other apps are not affected by it. The token response of a refresh contains the ``patient`` of the refreshed access token, if it has one, but no ``encounter`` and an empty ``fhirContext``: that context is only returned with the token of the authorization itself.

Inferno test settings
---------------------

The Inferno test suite for ONC Certification (g)(10) Standardized API has tests using the "Inferno-Public" client. For this client, ``RequireClientSecret`` has to be set to ``false``.
The same suite also issues a launch id as part of test 3.3. For this to succeed, use the :ref:`firely_auth_endpoints_launchcontext` end point to request a dynamic launch context.

Below you will find the settings that can act as a reference for testing this suite. On top of that you will need to arrange:

For hosting (either directly with Kestrel as shown below, or with a reverse proxy that sits in front)

- SSL certificate for Firely Auth
- SSL certificate for Firely Server
- Configure both to use SSL protocols TLS 1.2 and 1.3

Necessary data:

- Pre-load one version of US-Core conformance resources to the Firely Server administration endpoint
  (please note :ref:`this warning<us-core_composite_parameters>`)
- Pre-load the example resource of the same version of US-Core to the regular endpoint

We have a full walkthrough of Inferno testing available as a whitepaper, see `our resources <https://fire.ly/resources/>`_.

.. note::
    Firely Auth 3.2.0 introduces a new end point ``launchContext``, which can be used to request a ``launch`` identifier dynamically. Therefore no need to configure the static ``LaunchIds`` in the Inferno client settings.
    See more details in the :ref:`firely_auth_endpoints_launchcontext` for requesting ``launch`` identifier dynamically

Firely Auth settings for Inferno
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Put these settings in ``appsettings.instance.json`` next to the executable. 

For Inferno you have to host it on https, with TLS 1.2 minimum. So you also need to provide a certificate for that (either to Kestrel as shown below, or to a reverse proxy that sits in front).

.. code-block:: json

  {
    "Kestrel": {
      "Endpoints": {
        "Http": {
          "Url": "http://localhost:5100"
        },
        "HttpsFromPem": {
          "Url": "https://localhost:5101",
          "SslProtocols": [ "Tls12", "Tls13" ],
          "Certificate": {
            "Path": "cert.pem",
            "KeyPath": "cert-key.pem"
          }
        }
    // Use "Https" option instead if you want to use a .pfx file. See https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints
    }
   },
    "FhirServer": {
      "Name": "Firely Server",
      "FHIR_BASE_URL": "<url where you host Firely Server>",
      "IntrospectionSecret": "secret"
    },
    "KeyManagement": {
      "RSA": {
        "SupportedAlgorithms": [
          "RS256",
          "RS384",
          "RS512"
        ]
      },
      "EC": {
        "SupportedAlgorithms": [
          "ES256",
          "ES384",
          "ES512"
        ]
      }
    },
    "Email": {
      "Type": "Smtp", // Smtp/SendGrid
      "FromEmailAddress": "", // the email address to use as sender
      "EmailTemplateFolder": "./Templates/EmailTemplates", // the path to the folder with the email templates
      "ActivateAccountEmailSubject": "Firely Server account activation.", // the subject that will be put in account activation emails
      "ForgotPasswordEmailSubject":  "Firely Server forgot password.", // the subject that will be put in forgot password emails
      //,"Smtp": { // either provide your smtp settings or your sendgrid settings
      //	"Server": "",
      //	"Port": 0,
      //	"RequiresAuthentication":true,
      //	"User": "",
      //	"Password": "",
      //	"UseSsl": true
      //}
      //,"SendGrid": {
      //    "ApiKey": ""
      //}
    },
    "ClientRegistration": {
      "AllowedClients": [
        {
          "ClientId": "Inferno",
          "ClientName": "Inferno",
          "Enabled": true,
          "RequireConsent": true,
          "RedirectUris": [ "https://inferno.healthit.gov/suites/custom/smart/launch", "https://inferno.healthit.gov/suites/custom/smart/redirect" ],
          "AllowedGrantTypes": [ "authorization_code" ],
          "ClientSecrets": [
            {
              "SecretType": "SharedSecret",
              "Secret": "secret"
            }
          ],
          "AllowFirelySpecialScopes": false,
          "AllowedSmartLegacyActions": [ "read", "write", "*" ],
          "AllowedSmartActions": [ "c", "r", "u", "d", "s" ],
          "AllowedSmartSubjects": [ "patient", "user" ],
          "AlwaysIncludeUserClaimsInIdToken": true,
          "RequirePkce": false,
          "AllowOfflineAccess": true,
          "AllowOnlineAccess": false,
          "RequireClientSecret": true,
          "AccessTokenLifetime": "01:00:00",
          "RefreshTokenLifetime": "90",
          "AccessTokenType": "Reference"
        },
        {
          "ClientId": "Inferno-Public",
          "ClientName": "InfernoPublic",
          "Enabled": true,
          "RequireConsent": true,
          "RedirectUris": [ "https://inferno.healthit.gov/suites/custom/smart/launch", "https://inferno.healthit.gov/suites/custom/smart/redirect"],
          "AllowedGrantTypes": [ "authorization_code" ],
          "AllowFirelySpecialScopes": false,
          "AllowedSmartLegacyActions": [ "read", "write", "*" ],
          "AllowedSmartActions": [ "c", "r", "u", "d", "s" ],
          "AllowedSmartSubjects": [ "patient", "user" ],
          "AlwaysIncludeUserClaimsInIdToken": true,
          "RequirePkce": false,
          "AllowOfflineAccess": true,
          "AllowOnlineAccess": false,
          "RequireClientSecret": false,
          "AccessTokenLifetime": "01:00:00",
          "RefreshTokenLifetime": "90",
          "AccessTokenType": "Reference"
        },
        {
          "ClientId": "Inferno-Bulk",
          "ClientName": "InfernoBulk",
          "Enabled": true,
          "RedirectUris": [ "https://inferno.healthit.gov/suites/custom/smart/launch", "https://inferno.healthit.gov/suites/custom/smart/redirect"],
          "AllowedGrantTypes": [ "authorization_code", "client_credentials" ],
          "AllowFirelySpecialScopes": false,
          "AllowedSmartLegacyActions": [ "read" ],
          "AllowedSmartActions": [ "c", "r", "u", "d", "s" ],
          "AllowedSmartSubjects": [ "system" ],
          "RequirePkce": false,
          "AllowOfflineAccess": true,
          "AllowOnlineAccess": false,
          "ClientSecrets": [
            {
              "SecretType": "JWK",
              "Secret": "{'e':'AQAB','kid':'b41528b6f37a9500edb8a905a595bdd7','kty':'RSA','n':'vjbIzTqiY8K8zApeNng5ekNNIxJfXAue9BjoMrZ9Qy9m7yIA-tf6muEupEXWhq70tC7vIGLqJJ4O8m7yiH8H2qklX2mCAMg3xG3nbykY2X7JXtW9P8VIdG0sAMt5aZQnUGCgSS3n0qaooGn2LUlTGIR88Qi-4Nrao9_3Ki3UCiICeCiAE224jGCg0OlQU6qj2gEB3o-DWJFlG_dz1y-Mxo5ivaeM0vWuodjDrp-aiabJcSF_dx26sdC9dZdBKXFDq0t19I9S9AyGpGDJwzGRtWHY6LsskNHLvo8Zb5AsJ9eRZKpnh30SYBZI9WHtzU85M9WQqdScR69Vyp-6Uhfbvw'}"
            },
            {
              "SecretType": "JWK",
              "Secret": "{'kty':'EC','crv':'P-384','x':'JQKTsV6PT5Szf4QtDA1qrs0EJ1pbimQmM2SKvzOlIAqlph3h1OHmZ2i7MXahIF2C','y':'bRWWQRJBgDa6CTgwofYrHjVGcO-A7WNEnu4oJA5OUJPPPpczgx1g2NsfinK-D2Rw','key_ops':['verify'],'ext':true,'kid':'4b49a739d1eb115b3225f4cf9beb6d1b','alg':'ES384'}"
            }
          ],
          "RequireClientSecret": true,
          "AccessTokenLifetime": "01:00:00",
          "RefreshTokenLifetime": "90",
          "AccessTokenType": "Jwt"
        }
      ]
    }
  }

Firely Server settings for Inferno
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Put these settings in appsettings.instance.json, next to the executable.

For Inferno you have to host it on https, with TLS 1.2 minimum. So you also need to provide a certificate for that (either to Kestrel as shown below, or to a reverse proxy that sits in front).

.. code-block:: json

  "Hosting": {
    "HttpPort": 4080,
    "HttpsPort": 4081, // Enable this to use https
    "CertificateFile": "<your-certificate-file>.pfx", //Relevant when HttpsPort is present
    "CertificatePassword" : "<cert-pass>", // Relevant when HttpsPort is present
    "SslProtocols": [ "Tls12", "Tls13" ] // Relevant when HttpsPort is present.
  },
  "SmartAuthorizationOptions": {
    "Enabled": true,
    "Filters": [
      {
        "FilterType": "Patient",
        "FilterArgument": "_id=#patient#"
      }
    ],
    "Authority": "<url where Firely Auth is hosted>",
    "Audience": "<url where you host Firely Server>", 
    "RequireHttpsToProvider": true, 
    "TokenIntrospection": {
        "ClientId": "Firely Server",
        "ClientSecret": "secret"
    },
    "ShowAuthorizationPII": false,
    //"AccessTokenScopeReplace": "-",
    "SmartCapabilities": [
      "LaunchStandalone",
      "LaunchEhr",
      //"AuthorizePost",
      "ClientPublic",
      "ClientConfidentialSymmetric",
      //"ClientConfidentialAsymmetric",
      "SsoOpenidConnect",
      "ContextStandalonePatient",
      "ContextStandaloneEncounter",
      "ContextEhrPatient",
      "ContextEhrEncounter",
      "PermissionPatient",
      "PermissionUser",
      "PermissionOffline",
      "PermissionOnline",
      "PermissionV1",
      //"PermissionV2",
      "ContextStyle",
      "ContextBanner"
    ]
  },
  //PipelineOptions: make sure that Vonk.Plugin.Smart is enabled
  "PipelineOptions": { 
    "PluginDirectory": "./plugins",
    "Branches": [
      {
        "Path": "/",
        "Include": [
          //all other default plugins...
          "Vonk.Plugin.Smart",
        ],
        "Exclude": [
          //...
        ]
      },
      {
        "Path": "/administration",
        "Include": [
          //...
        ],
        "Exclude": [
          //...
        ]
      }
    ]
  }


.. _SMART on FHIR V2 scopes: http://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html#scopes-for-requesting-clinical-data
.. _SMART on FHIR refresh tokens: http://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html#scopes-for-requesting-a-refresh-token
.. _SMART on FHIR authorization request: http://hl7.org/fhir/smart-app-launch/app-launch.html#request-4
