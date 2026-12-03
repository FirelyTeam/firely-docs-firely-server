.. _fs_settings_reference:

Firely Server settings reference
================================

Administration
--------------
::

    "Administration": {
    "Repository": "SQLite", //SQL / MongoDb

      "MongoDbOptions": {
        "ConnectionString": "mongodb://localhost/vonkadmin",
        "EntryCollection": "vonkentries"
      },
      "SqlDbOptions": {
        "ConnectionString": "connectionstring to your Firely Server Admin SQL Server database (SQL2012 or newer); Set MultipleActiveResultSets=True",
        "AutoUpdateDatabase": true,
        "MigrationTimeout": 1800, // in seconds
        "LogSqlQueryParameterValues": false
        //"AutoUpdateConnectionString" : "set this to the same database as 'ConnectionString' but with credentials that can alter the database. If not set, defaults to the value of 'ConnectionString'",
      },
      "SQLiteDbOptions": {
        "ConnectionString": "Data Source=./data/vonkadmin.db;Cache=Shared", //"connectionstring to your Firely Server Admin SQLite database (version 3 or newer), e.g. Data Source=c:/sqlite/vonkadmin.db;Cache=Shared"
        "AutoUpdateDatabase": true,
        "MigrationTimeout": 1800, // in seconds
        "LogSqlQueryParameterValues": false
        //"AutoUpdateConnectionString" : "set this to the same database as 'ConnectionString' but with credentials that can alter the database. If not set, defaults to the value of 'ConnectionString'"
      },
      "AllowedNetworks": [ "127.0.0.1", "::1" ], // i.e.: ["127.0.0.1", "::1" (ipv6 localhost), "10.1.50.0/24", "10.5.3.0/24", "31.161.91.98"]
    },

The ``Administration`` section is part of the :ref:`administration_api` and its repository.

.. _configure_license:

License
-------
::

    "License": {
        "LicenseFile": "firelyserver-trial-license.json"
    }


The :ref:`vonk_getting_started` explains how to obtain a licensefile for Firely Server. Once you have it, put the path to it in the ``LicenseFile`` setting. Note that in json you either use forward slashes (/) or double backward slashes (\\\\) as path separators.

Firely Server answers requests with ``HTTP 402 Payment Required`` when no valid license is loaded, when the license has expired, and, with an evaluation license, when Firely Server has been running for more than 12 hours. In that last case, restart Firely Server to continue your evaluation.

.. note::

  It is also possible to supply a license via an environment variable. This functionality is handy when Firely Server is running within a Docker container. See :ref:`license_as_environment_variable` for details.

.. _license_kinds:

License kinds
^^^^^^^^^^^^^

Each license has a kind. Firely Server writes it to the log at startup, as ``Kind of license``, and shows it on its home page.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Kind
     - Use it for
   * - Evaluation
     - Trying out Firely Server. Firely Server limits its uptime to 12 hours, and :ref:`Firely Server Ingest<tool_fsi>` limits the number of resources it loads.
   * - Production
     - Your production environments.
   * - Test
     - Your development, staging and other non-production environments. Your license agreement with Firely sets how many of them you may run, and with a professional license that is any number. Firely Server works the same as with a Production license, and the plugins in the license still determine which features are available. A Test license has an expiry date like any other license; contact Firely to renew it. Do not use a Test license in production.

To get a Test license for your non-production environments, :ref:`contact<vonk-contact>` Firely.

.. _configure_repository:

Repository
----------
::

    "Repository": "SQLite", //SQL / MongoDb


#. ``Repository``: Choose which type of repository you want. Valid values are:

  #. :ref:`SQL, for Microsoft SQL Server<configure_sql>`
  #. :ref:`SQLite<configure_sqlite>`
  #. :ref:`MongoDb<configure_mongodb>`


MongoDB
^^^^^^^
::

    "MongoDbOptions": {
      "ConnectionString": "mongodb://localhost/vonkdata",
      "EntryCollection": "vonkentries",
      "MaxLogLine": 300
    },

Refer to :ref:`configure_mongodb` for configuring the connection to your MongoDB databases.

SQL
^^^
::

    "SqlDbOptions": {
      "ConnectionString": "connectionstring to your Firely Server SQL Server database (SQL2012 or newer); Set MultipleActiveResultSets=True",
      "AutoUpdateDatabase": true,
      "MigrationTimeout": 1800, // in seconds
      "BulkDataExportTimeout": 300, // in seconds
      "PatientEverythingTimeout": 300, // in seconds, applies to the Patient $everything query (also used by $purge)
      "LogSqlQueryParameterValues": false
      //"AutoUpdateConnectionString" : "set this to the same database as 'ConnectionString' but with credentials that can alter the database. If not set, defaults to the value of 'ConnectionString'"
    },

Refer to :ref:`configure_sql` for configuring access to your SQL Server databases.

* ``BulkDataExportTimeout``: the command timeout for the queries of a Bulk Data Export, see :ref:`feature_bulkdataexport`.
* ``PatientEverythingTimeout``: the command timeout for the query that collects the resources of a Patient for :ref:`$everything <feature_patienteverything>` and for :ref:`$purge <erase>`. ``BulkDataExportTimeout`` does not apply to that query.

SQLite
^^^^^^
::

    "SQLiteDbOptions": {
      "ConnectionString": "Data Source=./data/vonkdata.db;Cache=Shared", //"connectionstring to your Firely Server SQLite database (version 3 or newer), e.g. Data Source=c:/sqlite/vonkdata.db",
      "AutoUpdateDatabase": true,
      "MigrationTimeout": 1800, // in seconds
      "LogSqlQueryParameterValues": false
      //"AutoUpdateConnectionString" : "set this to the same database as 'ConnectionString' but with credentials that can alter the database. If not set, defaults to the value of 'ConnectionString'"
    },

Refer to :ref:`configure_sqlite` for configuring access to your SQLite Server databases.

.. _hosting_options:

http and https
--------------
::

    "Hosting": {
      "HttpPort": 4080,
      //"HttpsPort": 4081, // Enable this to use https
      //"CertificateFile": "<your-certificate-file>.pfx", //Relevant when HttpsPort is present
      //"CertificatePassword" : "<cert-pass>", // Relevant when HttpsPort is present
      //"SslProtocols": [ "Tls12", "Tls13" ], // Relevant when HttpsPort is present.
      //"PathBase": "<subpath-to-firely-server>",
      "SendServerHeader": false, // Set to true to send the Server header (Kestrel) in responses
      //"IsHttp1AndHttp2": false, // Set to true to accept HTTP/2 next to HTTP/1.1
      "ClientCertificateMode": "NoCertificate", // NoCertificate, AllowCertificate, RequireCertificate, DelayCertificate
      //"ClientCertificateValidation": { // Relevant when HttpsPort is present. Available from Firely Server 6.12.0.
      //  "AllowedThumbprints": [],
      //  "TrustedCaCertificates": [],
      //  "RevocationMode": "NoCheck" // NoCheck, Online, Offline
      //},
      "Limits": {
          "MaxRequestBufferSize": 2097152 // Kestrel default: 1048576.
    }
    },
    
Refer to :ref:`configure_hosting` for enabling https and adjusting port numbers, and to :ref:`configure_hosting_http2` for ``IsHttp1AndHttp2``.

In case Firely Server is hosted behind a reverse proxy using a subpath as part of the base url, use the `PathBase` option to specify the path after the root to enable Firely Server to generate correct links in places where the absolute base url is used (e.g. in the ``Location`` header when returning an HTTP response). See `PathBase middleware <https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.usepathbaseextensions.usepathbase>`_ for more information. Only a single static path is allowed here. For more dynamic options using multiple paths, see support for the :ref:`X-Forwarded-Prefix header<xforwardedheader>`.

By default Firely Server does not send the ``Server`` header, which would reveal the web server (Kestrel) that it runs on. Set ``SendServerHeader`` to ``true`` to send it.

The `ClientCertificateMode` will instruct Firely Server to request or require a TLS client certificate. See `ASP .NET Core - Client Certificates <https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints?#configure-client-certificates-in-appsettingsjson>`_ for more information.

To check the client certificates that clients present, see :ref:`hosting_client_certificate_validation`.

The :code:`Limits` is mapped to 
`KestrelServerLimits <https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.core.kestrelserverlimits>`_
and allows to modify the default Kestrel limits by adding the relevant property. 
In the example above, the default value of 1048576 of the property :code:`MaxRequestBufferSize` is overriden by  2097152.
You could similarly modify the default value for the maximum number of concurrent connections, 
`MaxConcurrentConnections <https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.core.kestrelserverlimits.maxconcurrentconnections#microsoft-aspnetcore-server-kestrel-core-kestrelserverlimits-maxconcurrentconnections>`_, 
however, we recommend using a reverse proxy in front of Firely server, see :ref:`reverse proxy<deploy_reverseProxy>`, and let the reverse proxy take care of those aspects.

.. _hosting_client_certificate_validation:

Client certificate validation (mutual TLS / mTLS)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

   Available from Firely Server 6.12.0.

Use the section ``Hosting:ClientCertificateValidation`` for mutual TLS (mTLS) with client certificates. It applies when a client, or a reverse proxy that terminates mutual TLS, connects to the HTTPS listener of Firely Server and presents its own client certificate. Firely Server then checks that certificate against the thumbprints and the certificate authorities (CAs) that you list.

The section works together with ``Hosting:ClientCertificateMode`` and needs ``HttpsPort``. Set it in ``appsettings.instance.json``. Every setting in this section requires a restart of Firely Server.

.. code-block:: json

    "Hosting": {
      "HttpsPort": 4081,
      "HttpPort": null,
      "CertificateFile": "./certs/fs-server.pfx",
      "CertificatePassword": "<server-cert-pass>",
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
    }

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

**Interaction with ClientCertificateMode**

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

**Startup checks**

Firely Server does not start, and the error message names the setting that needs attention, when:

* The section is set and ``HttpsPort`` is not set.
* The section contains an unknown setting, for example a misspelled one.
* A thumbprint is malformed.
* A CA file is missing, empty or unreadable.
* The CA files contain no root CA.
* ``RevocationMode`` is not ``NoCheck``, ``Online`` or ``Offline``, or a list is given for it.
* ``ClientCertificateMode`` is not a valid name. This check applies with or without the section.

``HttpPort`` is not affected by the section. When ``HttpPort`` is open next to the HTTPS listener, Firely Server logs a warning, because clients on ``HttpPort`` are not asked for a client certificate. Set ``"HttpPort": null`` to close it.

**Environment variables**

You can set these keys with environment variables. The prefix is ``VONK_``, a nested key uses ``__``, and a list item uses ``__<index>``. Write each list item with its index. Firely Server does not start when a list is given without the index.

.. code-block:: text

    VONK_Hosting__ClientCertificateMode=RequireCertificate
    VONK_Hosting__ClientCertificateValidation__AllowedThumbprints__0=0123456789ABCDEF0123456789ABCDEF01234567
    VONK_Hosting__ClientCertificateValidation__TrustedCaCertificates__0=/app/certs/client-root-ca.pem
    VONK_Hosting__ClientCertificateValidation__TrustedCaCertificates__1=/app/certs/client-intermediate-ca.pem
    VONK_Hosting__ClientCertificateValidation__RevocationMode=NoCheck

The settings load in this order: ``appsettings.default.json``, ``appsettings.json``, environment variables, ``appsettings.<env>.json`` and then ``appsettings.instance.json``. The instance file wins over an environment variable. If you run Firely Server in a container, make sure that the certificate files are available at the configured paths.

**Logging**

* At startup, Firely Server logs an ``Information`` line with the number of allowed thumbprints, the number of trusted CA certificates and the revocation mode, and a ``Warning`` for each trusted CA that has expired.
* A rejected client certificate logs one ``Debug`` line with its SHA-1 and SHA-256 thumbprints and the reason. To see it, set the log level of the category ``Vonk.Server.Program`` to ``Debug`` in ``logsettings.instance.json``, and lower the ``restrictedToMinimumLevel`` of the sink that you read.
* A rejection happens in the TLS handshake, so a client such as curl reports a TLS error and no HTTP status. A client without a client certificate under ``RequireCertificate`` is refused before the validation runs, and nothing is logged at the default log levels.

**Limitations**

* The mutual TLS (mTLS) validation applies to the whole HTTPS port. You cannot limit it to specific paths or pipelines. To require client certificates for only some endpoints, place a reverse proxy or gateway in front of Firely Server that enforces the requirement for those routes, or run a dedicated Firely Server instance for them.
* Firely Server validates only the client certificate of the TLS connection. A client certificate that a reverse proxy forwards in a header is not validated by Firely Server.

For the same settings in Firely Auth, see :ref:`firely_auth_settings_clientcertificates`.

.. _validation_options:

Validation
----------
::

    "Validation": {
      "Parsing": "Permissive", // Permissive / Strict
      "Level": "Core", // Off / Core / Full - default: Core
      "FixInvalidPrimitiveTypes": true, // true / false - If true, invalid primitive types are fixed to the correct type where possible. If set to false, invalid primitive types are always returned as an error.
      "AllowedProfiles": [],
      "AdvisorRules": ""
    },


Refer to :ref:`feature_prevalidation`.

Terminology
-----------
::

      "Terminology": {
      "MaxExpansionSize": 650,
      "AlwaysExpandFlat": false, // true / false - If true, the expansions Firely Server makes itself are always flat (no nested codes), whatever excludeNested the request sends.
      // Optional: configure one or more CAR files for advanced terminology support (requires http://fire.ly/advanced-terminology license)
      //"ConformanceArchives": [
      //  {
      //    "Path": "/data/terminology/SCT.cs.car"
      //  },
      //  {
      //    "Path": "/data/terminology/LOINC.cs.car"
      //  }
      //],
      "LocalTerminologyService": {
        "Order": 10,
        "PreferredSystems": [ "http://hl7.org/fhir" ],
        "SupportedInteractions": [ "ValueSetValidateCode", "Expand", "FindMatches", "Lookup" ], // ValueSetValidateCode, Expand, FindMatches, Lookup
        "SupportedInformationModels": [ "Fhir3.0", "Fhir4.0", "Fhir5.0" ]
      }
      //Example settings for remote services:
      //, 
      //"RemoteTerminologyServices": [
      //  {
      //    "Order": 20,
      //    "PreferredSystems": [ "http://snomed.info/sct" ],
      //    "SupportedInteractions": [ "ValueSetValidateCode", "Expand", "Lookup", "Translate", "Subsumes", "Closure" ], // ValueSetValidateCode, Expand, Lookup, Translate, Subsumes, Closure
      //    "SupportedInformationModels": [ "Fhir4.0" ],
      //    "Endpoint": "https://r4.ontoserver.csiro.au/fhir/",
      //    "MediaType": "application/fhir+xml"
      //  },
      //  {
      //    "Order": 30,
      //    "PreferredSystems": [ "http://loinc.org" ],
      //    "SupportedInteractions": [ "ValueSetValidateCode", "Expand", "Translate" ],
      //    "SupportedInformationModels": [ "Fhir3.0", "Fhir4.0" ],
      //    "Endpoint": "https://fhir.loinc.org/",
      //    "Username": "",
      //    "Password": "",
      //    "ClientId": "",
      //    "ClientSecret": "",
      //    "TokenEndpoint": "",
      //    "Scopes": "",
      //    "RemoteTerminologyAuthentication": "Basic", // Off (default, no credentials sent), Basic or JwtClientCredentials
      //  }
      //]
    },

Refer to :ref:`feature_terminology` and :ref:`feature_advanced_terminology`.

.. _configure_cache:

Cache of Conformance Resources
------------------------------
::

  "ConformanceCache": {
    "MaxConformanceResources": 5000,
    "SlidingExpirationSeconds": 3600
   }

Firely Server caches StructureDefinitions and other conformance resources that are needed for (de)serialization and validation in memory.

* ``MaxConformanceResources`` sets the maximum number of cached conformance resources. If more entries are added, the least recently used entries are discarded.
* ``SlidingExpirationSeconds`` sets the sliding expiration time for cached conformance resources. Every read resets the timer. Increase this value when dependent resources (for example CQL libraries and their dependencies) are compiled or resolved over a longer period.

If you frequently encounter a delay when requesting less used resource types, a larger value for these settings may help. If you are very restricted on memory, lower ``MaxConformanceResources``.


.. _bundle_options:

Search size
-----------
::

    "BundleOptions": {
        "DefaultTotal": "none", // Allowed values: none, accurate
        "DefaultCount": 10,
        "MaxCount": 50
        //,"DefaultSort": "-_lastUpdated"
    },


The Search interactions returns a bundle with results. Users can specify the number of results that they want to receive in one response with the ``_count`` parameter. Also see :ref:`navigational_links` .

* ``DefaultCount`` sets the number of results if the user has not specified a ``_count`` parameter.
* ``MaxCount`` sets the number of results in case the user specifies a ``_count`` value higher than this maximum. This is to protect Firely Server from being overloaded.
* ``DefaultCount`` should be less than or equal to ``MaxCount``
* ``DefaultSort`` is what search results are sorted on if no sort order is specified in the request. If a sort order is specified, this is still added as the last sort clause. It is commented out in the default settings, so by default searches have no implicit sort order.
* ``DefaultTotal`` sets default total behaviour for search requests if not specified in the request itself.

.. _sizelimits_options:

Protect against large input
---------------------------
::

    "SizeLimits": {
        "MaxResourceSize": "1MiB",
        "MaxBatchSize": "5MiB",
        "MaxBatchEntries": 200
    },

* ``MaxResourceSize`` sets the maximum size of a resource that is sent in a create or update.
* ``MaxBatchSize`` sets the maximum size of a batch or transaction bundle.
  (Note that a POST http(s)://<firely-server-endpoint>/Bundle will be limited by MaxResourceSize, since the bundle must be processed as a whole then.)
* ``MaxBatchEntries`` limits the number of entries that is allowed in a batch or transaction bundle.
* The values for ``MaxResourceSize`` and ``MaxBatchSize`` can be expressed in b (bytes, the default), kB (kilobytes), KiB (kibibytes), MB (megabytes), or MiB (mebibytes).
  Do not put a space between the amount and the unit.

  .. note::

    Before Firely Server (Vonk) version 0.7.1, this setting was named ``BatchOptions`` and the logs will show a warning that it
    is deprecated when you still have it in your appsettings file.

.. _configure_reindex:

Reindexing for changes in SearchParameters
------------------------------------------
::

    "ReindexOptions": {
        "BatchSize": 100,
        "MaxDegreeOfParallelism": 10
    },

See :ref:`feature_customsp_reindex_configure`.

.. _fhir_capabilities:

FHIR Capabilities
-----------------
::

  "FhirCapabilities": {
    "AllowCreateOnUpdate": true|false
    "ConditionalDeleteOptions": {
      "ConditionalDeleteType": "Single", // Single or Multiple,
      "ConditionalDeleteMaxItems": 1
    },
    "SearchOptions": {
      "MaximumIncludeIterationDepth": 1,
      "AnonymizationSettings": { // when the SearchAnonymization plugin is loaded, these settings will be used
        "PagingLifetime": 10,// in minutes, the time an anonymized link is valid
        "FallbackToEmbeddedEncryptionKey" :  true, // if true and there are no keys provided or the last provided key is no longer valid, the server will use the embedded key to encrypt.
        //"EncryptionKeys": [ // a JWKS to use for paging encryption
        //    {
        //        "kty": "oct", // all keys should be of type oct
        //        "k": "AyM1SysPpbyDfgZld3umj1qzKObwVMkoqQ-EstJQLr_T-1qS0gZH75aKtMN3Yj0", // only base64url encoded keys are supported
        //        "exp": "2099-12-31" // the expiration date of the key, this is a custom property and has to be added. Time will be ignored
        //    }
        //]
      },
      "WarnOnVersionMismatches": false
    }
  },

See :ref:`restful_crud` and :ref:`restful_search`.

.. _disable_interactions:

Enable or disable interactions
------------------------------

The ``Operations`` section provides granular control over each operation, allowing you to enable/disable and configure authorization requirements for standard and custom operations.

Example configuration for enabling a custom operation:

.. code-block:: json

    "Operations": {
      "$myCustomOperation": {
        "Name": "$myCustomOperation",
        "Level": ["Type"],
        "Enabled": true,
        "RequireAuthorization": "WhenAuthEnabled",
        "RequireTenant": "WhenTenancyEnabled"
      }
    }

Introduction
^^^^^^^^^^^^

Firely Server 6.0 introduces a completely revamped operations configuration structure that provides more granular control over each operation. This new structure unifies previously scattered configuration settings from multiple sections into a cohesive and comprehensive model.

**Key Benefits**

- **Unified Configuration**: All operation settings are now in one place
- **Granular Control**: Fine-grained control over individual operations
- **Explicit Configuration**: All configuration options are explicitly defined
- **Enhanced Security**: More detailed access control and authorization options

New Configuration Structure
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The new configuration uses a top-level ``Operations`` section that contains operation configurations organized by operation name:

.. code-block:: json

    "Operations": {
      "$closure": {
        "Name": "$closure",
        "Level": [
          "System"
        ],
        "Enabled": true,
        "RequireAuthorization": "WhenAuthEnabled",
        "RequireTenant": "Never"
      },
      "capabilities": {
        "Name": "capabilities",
        "Level": [
          "System"
        ],
        "Enabled": true,
        "RequireAuthorization": "Never",
        "RequireTenant": "Never"
      },
      "create": {
        "Name": "create",
        "Level": [
          "Type"
        ],
        "Enabled": true,
        "RequireAuthorization": "WhenAuthEnabled",
        "RequireTenant": "WhenTenancyEnabled"
      }
    }

For administrative operations, a similar structure exists under ``Administration.Operations``:

.. code-block:: json

    "Administration": {
      "Operations": {
        "$reindex": {
          "Name": "$reindex",
          "Level": [
            "System"
          ],
          "Enabled": true,
          "NetworkProtected": true
        },
        "$reset": {
          "Name": "$reset",
          "Level": [
            "System"
          ],
          "Enabled": true,
          "NetworkProtected": true
        }
      }
    }

Configuration Properties
^^^^^^^^^^^^^^^^^^^^^^^^

Each operation can be configured with the following properties:

.. list-table::
   :header-rows: 1
   :widths: 20 15 50 15

   * - Property
     - Type
     - Description
     - Availability
   * - ``Name``
     - string
     - The operation name, matching the key in the Operations dictionary
     - Regular & Admin
   * - ``Level``
     - array of strings
     - The level(s) at which the operation is available: "System", "Type", and/or "Instance"
     - Regular & Admin
   * - ``Enabled``
     - boolean
     - Whether the operation's HTTP endpoints are enabled. Note: Disabling an operation only prevents HTTP access; any associated background services or task processors may continue to run if the plugin is loaded
     - Regular & Admin
   * - ``RequireAuthorization``
     - string
     - Authorization requirement: "WhenAuthEnabled", "Always", or "Never"
     - Regular only
   * - ``OperationScope``
     - string
     - Required token scope for the operation (only applies when authorization is enabled)
     - Regular only
   * - ``NetworkProtected``
     - boolean
     - Whether the operation is restricted to allowed networks
     - Admin only
   * - ``RequireTenant``
     - string
     - Tenant requirement: "WhenTenancyEnabled", "Always", or "Never"
     - Regular only

Migration from Previous Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The new configuration structure replaces several previous configuration sections. Here's how to migrate your existing configuration:

**1. SupportedInteractions Section**

**Before (v5.x):**

.. code-block:: json

    "SupportedInteractions": {
      "InstanceLevelInteractions": "read, vread, update, delete, history, conditional_delete, conditional_update, $validate",
      "TypeLevelInteractions": "create, search, history, $validate, $snapshot, conditional_create",
      "WholeSystemInteractions": "capabilities, batch, transaction, history, search, $validate"
    }

**After (v6.x):**

For each operation, create an entry in the ``Operations`` section with appropriate settings. For standard operations, these are provided by default.

**2. Administration Security OperationsToBeSecured**

**Before (v5.x):**

.. code-block:: json

    "Administration": {
      "Security": {
        "AllowedNetworks": ["127.0.0.1", "::1"],
        "OperationsToBeSecured": ["reindex", "reset", "preload", "importResources"]
      }
    }

**After (v6.x):**

For each operation in ``OperationsToBeSecured``, set ``NetworkProtected`` to ``true`` in the corresponding operation configuration:

.. code-block:: json

    "Administration": {
      "AllowedNetworks": ["127.0.0.1/32", "::1/128"],
      "Operations": {
        "$reindex": {
          "Name": "$reindex",
          "Level": ["System"],
          "Enabled": true,
          "NetworkProtected": true
        },
        // other operations...
      }
    }

Note that the name of the operation is now prefixed with a "$" sign.

**3. SmartAuthorizationOptions Protected**

**Before (v5.x):**

.. code-block:: json

    "SmartAuthorizationOptions": {
      "Protected": {
        "Resource": ["Patient", "Observation"],
        "Operation": ["$lastn", "$everything"]
      }
    }

**After (v6.x):**

For each operation in ``SmartAuthorizationOptions.Protected.Operation``, set ``RequireAuthorization`` to ``"WhenAuthEnabled"`` or ``"Always"`` in the corresponding operation configuration:

.. code-block:: json

    "Operations": {
      "$lastn": {
        "Name": "$lastn",
        "Level": ["Type", "Instance"],
        "Enabled": true,
        "RequireAuthorization": "Always",
        "RequireTenant": "WhenTenancyEnabled"
      },
      "$everything": {
        "Name": "$everything",
        "Level": ["Instance"],
        "Enabled": true,
        "RequireAuthorization": "Always",
        "RequireTenant": "WhenTenancyEnabled"
      }
    }

Operation Configuration Options
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Authorization Options**

The ``RequireAuthorization`` property has three possible values:

1. ``"WhenAuthEnabled"`` (Default): Authorization is required only when authorization is enabled in Firely Server
2. ``"Always"``: Authorization is always required, server start is prevented when authorization is disabled
3. ``"Never"``: Authorization is never required, even if server authorization is enabled

This property is only configurable for standard FHIR operations under the main ``Operations`` section. Administrative operations have fixed authorization behavior that cannot be changed.

**Operation Scope**

The ``OperationScope`` property defines the required token scope for an operation. This setting only applies when authorization is enabled in Firely Server.

* If you do not provide a scope, the access token will not need to include any specific scope to perform this operation
* If you provide a scope, the access token must include that scope to perform this operation
* For standard scopes, refer to the SMART on FHIR scopes documentation (e.g., patient/Patient.read, user/Observation.write)

For example, if you configure an operation with ``"OperationScope": "http://server.fire.ly/auth/scope/erase-operation"``, then any access token used to access this operation must include the "http://server.fire.ly/auth/scope/erase-operation" scope.

**Network Protection Options**

The ``NetworkProtected`` property controls access restrictions based on IP networks:

1. ``true``: The operation can only be accessed from networks defined in the ``Administration.AllowedNetworks`` configuration
2. ``false`` (Default): The operation can be accessed from any network

Important: This property is only applicable to administrative operations (under the ``Administration.Operations`` section). It cannot be used with standard FHIR operations and is specifically designed to restrict sensitive administrative operations to specific IP networks.

**Multi-tenancy Options**

The ``RequireTenant`` property controls whether an operation requires tenant information with three possible values:

1. ``"WhenTenancyEnabled"`` (Default): The operation requires tenant information only when VirtualMultitenancy is enabled
2. ``"Always"``: The operation always requires tenant information; server start is prevented when VirtualMultitenancy is disabled
3. ``"Never"``: The operation never requires tenant information, even if VirtualMultitenancy is enabled

When VirtualMultitenancy is enabled:
- Operations with ``RequireTenant: "WhenTenancyEnabled"`` will require a tenant to be specified in the request
- Operations with ``RequireTenant: "Always"`` will require a tenant to be specified in the request
- Operations with ``RequireTenant: "Never"`` will work without a tenant specification

When VirtualMultitenancy is disabled:
- Operations with ``RequireTenant: "WhenTenancyEnabled"`` will work without tenant information
- Operations with ``RequireTenant: "Always"`` will prevent Firely Server from starting
- Operations with ``RequireTenant: "Never"`` will work without tenant information

This property is only applicable to standard FHIR operations (under the main ``Operations`` section). Administrative operations do not support this property as they operate at the system level across all tenants.
See :ref:`feature_multitenancy` for more details about multitenancy.

Example Configuration
^^^^^^^^^^^^^^^^^^^^^

Here's an example of the new operation configuration structure:

.. code-block:: json

    {
      "Operations": {
        "$closure": {
          "Name": "$closure",
          "Level": ["System"],
          "Enabled": true,
          "RequireAuthorization": "WhenAuthEnabled",
          "RequireTenant": "Never"
        },
        "capabilities": {
          "Name": "capabilities",
          "Level": ["System"],
          "Enabled": true,
          "RequireAuthorization": "Never",
          "RequireTenant": "Never"
        },
        "create": {
          "Name": "create",
          "Level": ["Type"],
          "Enabled": true,
          "RequireAuthorization": "WhenAuthEnabled",
          "RequireTenant": "WhenTenancyEnabled"
        },
        "$validate": {
          "Name": "$validate",
          "Level": ["System", "Type", "Instance"],
          "Enabled": true,
          "RequireAuthorization": "WhenAuthEnabled",
          "RequireTenant": "WhenTenancyEnabled",
          "OperationScope": "validation"
        }
      },
      "Administration": {
        "AllowedNetworks": ["127.0.0.1/32", "::1/128"],
        "Operations": {
          "$reindex": {
            "Name": "$reindex",
            "Level": ["System"],
            "Enabled": true,
            "NetworkProtected": true
          },
          "$reset": {
            "Name": "$reset",
            "Level": ["System"],
            "Enabled": true,
            "NetworkProtected": true
          }
        }
      }
    }

**Custom Operations**

For custom operations, you need to explicitly add them to the ``Operations`` section with all required properties. Core operations like read, create, update, etc. are enabled by default, but custom operations must be explicitly configured.

.. code-block:: json

    "Operations": {
      "$myCustomOperation": {
        "Name": "$myCustomOperation",
        "Level": ["Type"],
        "Enabled": true,
        "RequireAuthorization": "WhenAuthEnabled",
        "RequireTenant": "WhenTenancyEnabled",
        "OperationScope": "custom-operation"
      }
    }

.. _supportedmodel:

Restrict supported resources and SearchParameters
-------------------------------------------------
::

   "SupportedModel": {
     "RestrictToResources": [ "Patient", "Observation" ],
     "RestrictToSearchParameters": ["Patient.active", "Observation.patient"],
     "RestrictToCompartments": ["Patient"]
   },

By default, Firely Server supports all ResourceTypes, SearchParameters and CompartmentDefinitions from the specification. They are loaded from the :ref:`specification.zip <conformance_specification_zip>`.
If you want to limit support, you can do so with the configuration above. This is primarily targeted towards Facade builders, because they have to provide an implementation for everything that is supported.

Be aware that:

* the '_type', '_id' and '_lastupdated' search parameters on the base Resource type must be supported and cannot be disabled
* the Administration API requires support for the 'url' search parameter on the StructureDefinition type and this cannot be disabled
* this uses the search parameter names, not the path within the resource - so for example to specify `Patient.address.postalCode <http://hl7.org/fhir/R4/patient.html#search>`_ as a supported location, you'd use ``"Patient.address-postalcode"``
* if the support of `AuditEvent` resources is disabled, the AuditEvents will not get generated (see :ref:`audit_event_logging`).

.. _settings_subscriptions:

Subscriptions
-------------
::

    "SubscriptionEvaluatorOptions": {
        "Enabled": true,
        "RepeatPeriod": 20000,
        "SubscriptionBatchSize" : 1
    },

See :ref:`feature_subscription`.

.. _configure_admin_import:

SearchParameters and other Conformance Resources
------------------------------------------------
::

    "AdministrationImportOptions": {
        "ImportDirectory": "./vonk-import",
        "SimplifierProjects": [
          {
            "Uri": "https://stu3.simplifier.net/<your-project>",
            "UserName": "Simplifier user name",
            "Password": "Password for the above user name",
            "BatchSize": 20
          }
        ],
        "MaxInParallel": 1
    }

``MaxInParallel`` sets how many Conformance Resources are imported at the same time at startup. Use ``1`` for an SQLite administration database and ``10`` for SQL Server or MongoDB. See :ref:`parallel import at startup <conformance_import_parallel>`.

See :ref:`conformance` and :ref:`feature_customsp`.

.. _settings_smart:

SMART authorization
-------------------

The settings for authorization with SMART on FHIR are covered in :ref:`Firely Auth<feature_accesscontrol_config>`.

.. _information_model:

Information model
-----------------

Firely Server supports the use of multiple information models (currently FHIR STU3, R4, and R5) simultaneously. The ``InformationModel`` section contains the related settings.
By default, Firely Server serves both versions from the root of your web service, defaulting to R4 when the client does not use Accept or _format to specify either one. Mapping a path or a subdomain to a specific version creates an additional URI serving only that particular version.
::

  "InformationModel": {
    "Default": "Fhir4.0", // information model to use when none is specified in either mapping, the _format parameter or the ACCEPT header
    "IncludeFhirVersion": ["Fhir4.0", "Fhir5.0"],
    "Mapping": {
      "Mode": "Off"
      //"Mode": "Path", // yourserver.org/r3 => FHIR STU3; yourserver.org/r4 => FHIR R4
      //"Map": {
      //  "/R3": "Fhir3.0",
      //  "/R4": "Fhir4.0",
      //  "/R5": "Fhir5.0"
      //}
      //"Mode": "Subdomain", // r3.yourserver.org => FHIR STU3; r4.yourserver.org => FHIR R4
      //"Map": 
      //  {
      //    "r3": "Fhir3.0",
      //    "r4": "Fhir4.0",
      //    "r5": "Fhir5.0"
      //  }
    }
  },

See :ref:`feature_multiversion`.

.. _http_options:

Response options
----------------
::

    "HttpOptions": {
      "DefaultResponseType": "application/fhir+json"
    }

* If no mediatype is specified in an ``Accept`` header, use the ``DefaultResponseType``.
* Options are ``application/fhir+json`` or ``application/fhir+xml``
* Firely Server will attach the mimetype parameter ``fhirVersion`` based on the FHIR version that is requested (see :ref:`feature_multiversion`).

Task File Management and Bulk Data Export
-----------------------------------------
::

  "TaskFileManagement": {
    "StorageService": {
          "StorageType": "LocalFile", // LocalFile / AzureBlob / AzureFiles
          "StoragePath": "./taskfiles",
          "ContainerName": "firelyserver" // For AzureBlob / AzureFiles only
      }
  },

::

  "BulkDataExport": {
    "RepeatPeriod": 60000, //ms
    "AdditionalResources": [ "Organization", "Location", "Substance", "Device", "Medication", "Practitioner" ] // included referenced resources, additional to the Patient compartment resources
  },

Refer to :ref:`feature_bulkdataexport`.

.. _patient_everything_operation:

Patient Everything Operation
----------------------------
::

  "PatientEverythingOperation": {
    "AdditionalResources": [ "Organization", "Location", "Substance", "Device", "Medication", "Practitioner", "PractitionerRole" ], // included referenced resources, additional to the Patient compartment resources
    "SnapshotLifetime": "00:30:00" // MongoDB only: how long the pages of a $everything result can be read before a continuation link returns 410 Gone. From 10 minutes to 10 years.
  },

The Patient $everything operation returns all resources linked to a patient that are listed in the Compartment Patient. This section allows you to define additional resources that will be included in the resulting searchset bundle.

On MongoDB, ``SnapshotLifetime`` sets how long the pages of a result are kept before they expire; it has no effect on SQL Server, where every page is selected anew.

See :ref:`feature_patienteverything`.

.. _dqm_appsettings:

Quality Measure Operations
--------------------------
::

  "LibraryEvaluateOperation": {
    "RemoteDataEndpointsOnly": false,
    "MaxCachedCompiledLibraries": 32,
    "DataEndpoint": [],
    "ForwardedHeaders": []
  },
  "MeasureEvaluateOperation": {
    "MaxSubjectsForSynchronousGroupBasedMeasureEvaluation": 1000,
    "MaxDegreeOfParallelism": 2,
    "MaxPrefetchedSubjects": 4,
    //"MaxDuration": "00:05:00"
  },

The ``LibraryEvaluateOperation`` section configures the ``Library/$evaluate`` operation, which is also used by ``Measure/$evaluate-measure`` and ``$cql``:

* ``RemoteDataEndpointsOnly``: When set to ``true``, an evaluation never reads data from the database of Firely Server: a request that does not set the ``useServerData`` parameter to ``false`` is rejected. Default ``false``.
* ``MaxCachedCompiledLibraries``: The maximum number of compiled CQL libraries kept loaded in memory for reuse across evaluations. ``0`` disables the reuse; a value below ``0`` is rejected at startup. Default ``32``. See :ref:`feature_library_evaluate_compiled_library_cache`.
* ``DataEndpoint``: The remote data endpoints that data can be retrieved from, with the authentication used for each of them. Default empty. See :ref:`feature_external_data_endpoints`.
* ``ForwardedHeaders``: The names of the HTTP request headers that are forwarded from the incoming request to the requests to a remote data endpoint. Default empty.

See :ref:`Library/$evaluate - Configuration <feature_library_evaluate_configuration>` for details.

The ``MeasureEvaluateOperation`` section configures the ``Measure/$evaluate-measure`` operation:

* ``MaxSubjectsForSynchronousGroupBasedMeasureEvaluation``: The maximum number of distinct patients in a Group that is used as the subject of an evaluation. A request for a Group with more distinct patients is rejected with HTTP status code ``422``. Default ``1000``.
* ``MaxDegreeOfParallelism``: The maximum number of Measure groups evaluated concurrently per subject. Set it to ``1`` to evaluate the groups one after the other; a value below ``1`` is rejected at startup. Default ``2``.
* ``MaxPrefetchedSubjects``: The maximum number of subjects whose data is retrieved from the database of Firely Server ahead, concurrently, while the current subject is evaluated. Each of them can use a database connection while its data is retrieved, and holds its data in memory until it has been evaluated. Set it to ``0`` to retrieve the data of each subject only when its evaluation starts; a value below ``0`` or above ``16`` is rejected at startup. Default ``4``.
* ``MaxDuration``: The longest one ``Measure/$evaluate-measure`` request may evaluate, as a time span (``[d.]hh:mm:ss``, at most about 49 days). When it passes, the request is answered with HTTP status code ``503``. A value of zero or less is rejected at startup. Not set by default, which leaves evaluations unbounded. See :ref:`feature_cql_cancellation`.

See :ref:`Measure/$evaluate-measure - Configuration <feature_measure_evaluate_configuration>` for details, and :ref:`feature_opentelemetry_cql` for tracing these operations.

.. _uri_conversion:

URI conversion on import and export
-----------------------------------

Upon importing, Firely Server converts all references expressed as absolute URIs, with the root corresponding to the server URL, and stores them as *relative URIs* in the database.
For example, ``"reference": "https://someHost/fhir/Patient/someId"`` will be stored as ``"reference": "Patient/someId"``.

By default, GET requests to Firely Server will return *absolute URIs* by adding the root server location to each relative URI. The response headers ``Location`` and ``Content-Location`` will also contain absolute URIs.
For example, ``"reference": "Patient/someId"`` stored in the database for Firely Server hosted at ``http://localhost:8080`` will return in a REST API response as ``"reference": "http://localhost:8080/Patient/someId"``.
This behavior can be disabled with the setting ``ReturnAbsoluteReferences``. Note that the setting is still in beta and is subject to change in future release of Firely Server.

In addition, any element of type ``url`` or ``uri`` can also be converted upon import or export, as long as the FHIR path 
corresponding to the element in the FHIR resource are listed in the setting ``UrlMapping`` :

::

  "UrlMapping": {
     "ReturnAbsoluteReferences": true,
     "AdditionalPathsToMap": [
       "DocumentReference.content.attachment.url",
       "Bundle.entry.resource.content.attachment.url"
     ]
   },

Finally, the Bulk Data Export feature of Firely Server returns *relative URIs*. See :ref:`feature_bulkdataexport` for more information.

Binary Wrapper
--------------
::

    "Vonk.Plugin.BinaryWrapper": {
    "RestrictToMimeTypes": [ "application/pdf", "text/plain", "text/csv", "image/png", "image/jpeg" ]
  },

Refer to :ref:`plugin_binarywrapper`.

Auditing
--------
::

  "Audit": {
    "AuditEventSignatureEnabled": false,
    "AuditEventSignatureSecret": {
      "SecretType": "JWKS",
      "Secret": ""
    },
    "AsyncProcessingRepeatPeriod" : 10000,
    "AuditEventVerificationBatchSize" : 20,
    "ExcludedRequests": [],
    "InvalidAuditEventProcessingThreshold" : 100
  },

Refer to :ref:`feature_auditing`.

.. _configure_cors:


Cross Origin Resource Sharing (CORS)
------------------------------------

::

  "AllowedOrigins": [
    "https://*"
  ]

Since Firely Server provides an API that is expected to be consumed by applications from different domains, CORS is enabled for any origin.
However they need to be initiated using a https connection. 

.. _settings_pipeline:

Configuring the Firely Server Pipeline
--------------------------------------

You can add your own plugins to the Firely Server pipeline, or control which of the standard Firely Server plugins
are used for your Firely Server, by changing the ``PipelineOptions``.
::

  "PipelineOptions": {
    "PluginDirectory": "./plugins",
    "Branches": [
      {
        "Path": "/",
        "Include": [
          "Vonk.Core",
          "Vonk.Fhir.R3",
          "Vonk.Fhir.R4",
          "Vonk.Fhir.R5",
          // etc.
        ],
        "Exclude": [
        ]
      },
      {
        "Path": "/administration",
        "Include": [
          "Vonk.Core",
          "Vonk.Fhir.R3",
          "Vonk.Fhir.R4",
          "Vonk.Fhir.R5",
          // etc.
        ],
        "Exclude": [
          "Vonk.Plugin.Operations"
        ]
      }
    ]
  }

It is possible to disable a specific information model by removing Vonk.Fhir.R3, Vonk.Fhir.R4, or Vonk.Fhir.R5 from the pipeline

Please note the warning on merging arrays in :ref:`configure_levels`.

See :ref:`vonk_plugins` for more information and an example custom plugin.
