.. |br| raw:: html

   <br />

.. _configure_hosting:

Configure http and https
========================

You can enable http and/or https and adjust the port numbers of Firely Server as described below.

Changing the port number
------------------------

By default Firely Server will run on port 4080 of your system. You can change the port setting by overriding it as described in :ref:`configure_change_settings`:

*	Navigate to your Firely Server working directory
*	Find this setting:
	::

		"Hosting": {
			"HttpPort": 4080
		}

*	Change the number to the port number you want


Changing from http to https
---------------------------

If you need your server to run on https instead of http, follow these steps:

*	Navigate to the location where you extracted the Firely Server files.
*	Find these settings:

    ::

		"Hosting": {
			"HttpPort": 4080,
			"HttpsPort": 4081, // Enable this to use https
			"CertificateFile": "<your-certificate-file>.pfx", //Relevant when HttpsPort is present
			"CertificatePassword" : "<cert-pass>" // Relevant when HttpsPort is present
		},

*	Uncomment the lines for :code:`HttpsPort`, :code:`CertificateFile` and :code:`CertificatePassword`.
*	Set the :code:`HttpsPort` to the port of your liking (standard https port is 443)
*	Set :code:`CertificateFile` to the location of the `.pfx` file that contains the certificate for your site
*	Set :code:`CertificatePassword` to the password for the certificate file.

    ..	note::

        We recommend setting this value as an environment variable for security reasons::

	    	VONK_Hosting:CertificatePassword=<password>

..


	To set this:

	+ In Powershell run:|br| 
	  ``> $env:VONK_Hosting:CertificatePassword="my_password"``
	  |br| where `my_password` is the password for the `.pfx` file
	+ or go to your `System`, open the `Advanced system settings` --> `Environment variables` and create a new variable
	  with the name :code:`VONK_Hosting:CertificatePassword` and the value set to your password

*   You can choose to comment-out the ``HttpPort`` setting, so Firely Server will no longer be available through unsecured http.

.. _configure_hosting_http2:

Enabling HTTP/2
---------------

By default Firely Server only accepts HTTP/1.1. To accept HTTP/2 as well, set ``IsHttp1AndHttp2`` to ``true``:

::

	"Hosting": {
		"HttpsPort": 4081,
		"CertificateFile": "<your-certificate-file>.pfx",
		"CertificatePassword" : "<cert-pass>",
		"IsHttp1AndHttp2": true
	},

The setting applies to both the ``HttpPort`` and the ``HttpsPort``. A client and Firely Server agree on HTTP/2 during the TLS handshake, so in practice HTTP/2 is only used on the ``HttpsPort``. On the ``HttpPort``, clients keep using HTTP/1.1.
If Firely Server runs behind a reverse proxy, it is the proxy that has to support HTTP/2 towards the clients.

.. _configure_hosting_client_certificates:

Requiring client certificates (mutual TLS / mTLS)
-------------------------------------------------

.. note::

   Available from Firely Server 6.12.0.

With mutual TLS (mTLS), the client also proves its identity with a client certificate during the TLS handshake. Use it when only known clients, or a reverse proxy that terminates mutual TLS, may reach Firely Server. It applies to the ``HttpsPort`` described above. Every setting in this section requires a restart of Firely Server.

Two settings control it:

* ``Hosting:ClientCertificateMode`` sets whether Firely Server asks for a client certificate. The default is ``NoCertificate``. The values are ``NoCertificate``, ``AllowCertificate``, ``RequireCertificate`` and ``DelayCertificate``. Use ``RequireCertificate`` to refuse clients that present no certificate.
* ``Hosting:ClientCertificateValidation`` checks the client certificate against the thumbprints and the certificate authorities (CAs) that you list.

Set them in ``appsettings.instance.json``. For example:

::

	"Hosting": {
		"HttpsPort": 4081,
		"HttpPort": null,
		"CertificateFile": "./certs/fs-server.pfx",
		"CertificatePassword" : "<server-cert-pass>",
		"ClientCertificateMode": "RequireCertificate",
		"ClientCertificateValidation": {
			"AllowedThumbprints": [
				"0123456789ABCDEF0123456789ABCDEF01234567"
			],
			"TrustedCaCertificates": [
				"./certs/client-root-ca.pem",
				"./certs/client-intermediate-ca.pem"
			],
			"RevocationMode": "NoCheck"
		}
	},

Settings of ClientCertificateValidation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 30 15 15 40
   :header-rows: 1

   * - Setting
     - Type
     - Default
     - Description
   * - ``AllowedThumbprints``
     - array of strings
     - ``[]``
     - The thumbprints of the accepted client (leaf) certificates: 40 hexadecimal characters (SHA-1) or 64 (SHA-256). The comparison is case-insensitive, and colons and spaces are ignored.
   * - ``TrustedCaCertificates``
     - array of strings
     - ``[]``
     - PEM or CER files with the CAs that a client certificate must chain up to. A PEM file may hold several certificates, a CER file holds one. A relative path resolves against the Firely Server directory. A path may start with ``%temp%``, which stands for the temp directory.
   * - ``RevocationMode``
     - string
     - ``NoCheck``
     - ``NoCheck``, ``Online`` or ``Offline``. With ``Online`` or ``Offline``, Firely Server rejects a certificate whose revocation status cannot be determined.

The validation rules are:

* A matching thumbprint is not enough on its own. Without ``TrustedCaCertificates``, the operating system must also trust the certificate. A self-signed client certificate cannot be accepted by thumbprint alone: add it to ``TrustedCaCertificates``.
* With ``TrustedCaCertificates``, only those CAs are trusted. The trust store of the machine or container is ignored. At least one of the listed certificates must be a root (self-signed) CA.
* List the intermediate CAs too, or have the client send them. Firely Server does not download certificates.
* When you set both ``AllowedThumbprints`` and ``TrustedCaCertificates``, the client certificate must satisfy both.
* A certificate with an extended key usage extension must allow client authentication.
* With both lists empty and ``RevocationMode`` set to ``NoCheck``, which is the default, Firely Server installs no extra validation and the default validation of the web server applies. ``RevocationMode`` on its own, without lists, turns on the revocation check for certificates that the operating system trusts.
* Once you use the section, TLS session resumption is off on the HTTPS listener.

Interaction with ClientCertificateMode
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - ``ClientCertificateMode``
     - Effect when ``ClientCertificateValidation`` is configured
   * - ``RequireCertificate``
     - Recommended. Clients without a valid client certificate are refused.
   * - ``AllowCertificate``
     - Firely Server starts and logs a warning. A client without a client certificate is accepted and skips the checks.
   * - ``DelayCertificate``
     - Firely Server does not start. No client certificate is requested in the TLS handshake.
   * - ``NoCertificate``
     - Firely Server does not start. No client certificate is requested.

Startup checks
^^^^^^^^^^^^^^

Firely Server does not start, and the error message names the setting that needs attention, when:

* The section is set and ``HttpsPort`` is not set.
* The section contains an unknown setting, for example a misspelled one.
* A thumbprint is malformed.
* A CA file is missing, empty or unreadable.
* The CA files contain no root CA.
* ``RevocationMode`` is not ``NoCheck``, ``Online`` or ``Offline``, or a list is given for it.
* ``ClientCertificateMode`` is not a valid name. This check applies with or without the section.

HttpPort
^^^^^^^^

``HttpPort`` is not affected by these settings. Clients on ``HttpPort`` are not asked for a client certificate. When ``HttpPort`` is open next to the HTTPS listener while ``ClientCertificateValidation`` is used, Firely Server logs a warning. Set ``"HttpPort": null`` to close it, as in the example above.

Environment variables
^^^^^^^^^^^^^^^^^^^^^

You can set these keys with environment variables. The prefix is ``VONK_``, a nested key uses ``__``, and a list item uses ``__<index>``. Write each list item with its index. Firely Server does not start when a list is given without the index.

.. code-block:: text

    VONK_Hosting__ClientCertificateMode=RequireCertificate
    VONK_Hosting__ClientCertificateValidation__AllowedThumbprints__0=0123456789ABCDEF0123456789ABCDEF01234567
    VONK_Hosting__ClientCertificateValidation__TrustedCaCertificates__0=/app/certs/client-root-ca.pem
    VONK_Hosting__ClientCertificateValidation__TrustedCaCertificates__1=/app/certs/client-intermediate-ca.pem
    VONK_Hosting__ClientCertificateValidation__RevocationMode=NoCheck

The settings load in this order: ``appsettings.default.json``, ``appsettings.json``, environment variables, ``appsettings.<env>.json`` and then ``appsettings.instance.json``. The instance file wins over an environment variable. If you run Firely Server in a container, make sure that the certificate files are available at the configured paths.

Logging
^^^^^^^

* At startup, Firely Server logs an ``Information`` line with the number of allowed thumbprints, the number of trusted CA certificates and the revocation mode, and a ``Warning`` for each trusted CA that has expired.
* A rejected client certificate logs one ``Debug`` line with its SHA-1 and SHA-256 thumbprints and the reason. To see it, set the log level of the category ``Vonk.Server.Program`` to ``Debug`` in ``logsettings.instance.json``, and lower the ``restrictedToMinimumLevel`` of the sink that you read.
* A rejection happens in the TLS handshake, so a client such as curl reports a TLS error and no HTTP status. A client without a client certificate under ``RequireCertificate`` is refused before the validation runs, and nothing is logged at the default log levels.

Limitations
^^^^^^^^^^^

* The mutual TLS (mTLS) validation applies to the whole HTTPS port. You cannot limit it to specific paths or pipelines. To require client certificates for only some endpoints, place a reverse proxy or gateway in front of Firely Server that enforces the requirement for those routes, or run a dedicated Firely Server instance for them.
* Firely Server validates only the client certificate of the TLS connection. A client certificate that a reverse proxy forwards in a header is not validated by Firely Server.

For the setting names and defaults, see :ref:`hosting_client_certificate_validation`. For the same settings in Firely Auth, see :ref:`firely_auth_settings_clientcertificates`.
