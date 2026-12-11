.. _feature_accesscontrol_permissions:

Permissions (AccessPolicy)
--------------------------

.. note::

  The features described on this page are available in the following :ref:`Firely Server editions <vonk_overview>`:

  * Firely Scale - 🌍 / 🇺🇸
  * Firely Prior Authorization - 🇺🇸

Firely Server supports enforcing custom permissions per user next to the granted authorization as part of a SMART on FHIR based access token.
In general, the access token represents the set of scopes that a client (e.g. a SMART app) is allowed to request. These scopes may not overlap with the set of scopes that the user using the app is allowed to request. Firely Server can therefore filter the granted access scopes for an authenticated user by using a custom AccessPolicy resource. 

The access policy decisions are based on HL7 SMART on FHIR scopes, both SMART on FHIR v1 and v2 scopes are supported.
The structure definitions defining AccessPolicyDefinition and AccessPolicy are preloaded in Firely Server and can be viewed on the administration endpoint API or in Simplifier under 
`Firely Server Definitions - Access Policy (R4) <https://simplifier.net/Vonk-ResourcesR4/~resources?text=access&fhirVersion=R4&sortBy=RankScore_desc>`_ .
The *AccessPolicyDefinition* resource controls the scopes which are permissible. 
The *AccessPolicy* resource contains the references to Patient, Group, Practitioner, PractitionerRole, Person, RelatedPerson and Device for which the AccessPolicyDefinition applies.
If a user (Patient, Practitioner, etc. - identified by the ``fhirUser`` claim) is not referenced by any AccessPolicy, the requested scopes are granted without filtering.

.. note::

    This functionality is a restrictive filter; it does not give additional scope permissions that were not requested by the client. 
    All previous documentation about compartments and filter argument settings still applies.

Filter Logic Examples:
^^^^^^^^^^^^^^^^^^^^^^
+-------------------------------+-------------------------------+------------------------------+
| Requested Scopes              | AccessPolicy Scopes           | Resulting Scope Permissions  |
+===============================+===============================+==============================+
| ``user/Patient.cr``           | ``user/Patient.r``            | ``user/Patient.r``           |
+-------------------------------+-------------------------------+------------------------------+
| ``user/Patient.*``            | ``user/Patient.r``            | ``user/Patient.r``           |
+-------------------------------+-------------------------------+------------------------------+
| ``user/Patient.c``            | ``user/Patient.r``            | ``no permission``            |
+-------------------------------+-------------------------------+------------------------------+
| ``user/*.r``                  | ``user/Patient.*``            | ``user/Patient.r``           |
+-------------------------------+-------------------------------+------------------------------+
| ``user/Device.cr,``           | ``user/Device.r,``            | ``user/Device.r``            |
|                               |                               |                              |
| ``user/DiagnosticReport.c``   | ``user/DiagnosticReport.r,``  |                              |
|                               |                               |                              |
|                               | ``user/Patient.r``            |                              |
+-------------------------------+-------------------------------+------------------------------+
| ``user/Device.crd,``          | ``user/*.cru``                | ``user/Device.cr,``          |
|                               |                               |                              |
| ``user/DiagnosticReport.r,``  |                               | ``user/DiagnosticReport.r``  |
|                               |                               |                              |
| ``user/Patient.d``            |                               |                              |
+-------------------------------+-------------------------------+------------------------------+
| ``user/Patient.crus,``        | ``user/Patient.rs``           | ``user/Patient.rs,``         |
|                               |                               |                              |
| ``user/Observation.*``        | ``user/Observation.rs``       | ``user/Observation.rs``      |
|                               |                               |                              |
| ``user/Encounter.rs``         |                               |                              |
+-------------------------------+-------------------------------+------------------------------+

Policy Creation Example:
^^^^^^^^^^^^^^^^^^^^^^^^

In the example below, we will create an ``AccessPolicyDefinition`` that allows users to read Patients and Observations, and a corresponding ``AccessPolicy`` that applies this definition to two Practitioners. With this access policy, the practitioners Alice and Bob will be able to read Patients and Observations, but they will have no access of any kind to other resources. Should they try to read or search for any other resource, they will receive a 403 Forbidden response once the access policy is applied.


1. Create an AccessPolicyDefinition resource on the administrative endpoint:

``PUT {{BASE_URL}}/administration/AccessPolicyDefinition/UserReadsPatients``

::

    {
        "resourceType": "AccessPolicyDefinition",
        "id": "UserReadsPatients",
        "url": "https://fire.ly/fhir/AccessPolicyDefinition/UserReadsPatients",
        "version": "1.0.0",
        "name": "UserReadsPatients",
        "status": "active",
        "policy": [
            {
                "type": {
                    "code": "smart-v1"
                },
                "restriction": [
                    "user/Patient.read",
                    "user/Observation.read"
                ]
            },
            {
                "type": {
                    "code": "smart-v2"
                },
                "restriction": [
                    "user/Patient.rs",
                    "user/Observation.rs",
                ]
            }
        ]
    }


2. Next create an AccessPolicy resource on the repository endpoint:

``PUT {{BASE_URL}}/AccessPolicy/AmbulatoryPractitioners``

::

    {
        "resourceType": "AccessPolicy",
        "id": "AmbulatoryPractitioners",
        "instantiatesCanonical": "https://fire.ly/fhir/AccessPolicyDefinition/UserReadsPatients",
        "subject": [
            {
                "reference": "Practitioner/Alice"
            },
            {
                "reference": "Practitioner/Bob"
            }
        ]
    }

.. note::

    Multiple AccessPolicy resources containing the same Reference will be combined. In the above example if the user Alice is found in another policy with ``user/Patient.c``, the resulting permission will be ``user/Patient.crs``.
    
    
    (**IMPORTANT**) AccessPolicy resources can only be accessed or modified with a system-level scope (e.g., ``system/AccessPolicy.*``). Patient-level scopes (``patient/AccessPolicy.*``) and user-level scopes (``user/AccessPolicy.*``) are not allowed and will be rejected with a 403 Forbidden response, regardless of whether the scope would be required for the request being executed. To manage AccessPolicy resources, administrators must use a client with proper system-level scope (``system/AccessPolicy.*`` or a subset of CRUDS operations).
    
    The access token used for AccessPolicy management must NOT have a fhirUser claim. Firely Server rejects a token that has both a fhirUser claim and any AccessPolicy scope, including ``system/AccessPolicy.*``, with a 403 Forbidden response. This applies to every request made with that token, also requests that don't involve AccessPolicy resources. The client used for AccessPolicy management should be:
    
    * Configured in the authorization server to have the proper allowed scopes
    * Only available to Firely Server administrators through proper access controls
    * Used via a client-credentials flow to obtain an access token with the necessary system-level scopes

3. Any request where the 'fhirUser' claim within an access token corresponds to any subject listed in the AccessPolicy, will be filtered according to the AccessPolicyDefinition.

.. _feature_accesscontrol_permissions_device:

Policy Example for a Backend Client (Device):
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A backend service that uses the client credentials flow and a system-level scope has no user. It can be represented by a ``Device`` instead, as described in :ref:`system_level_scopes`. The example below restricts such a client differently per resource type: it can read and search ``Patient`` and ``ClaimResponse``, read, search, create and update ``Observation``, only read ``Encounter``, and do nothing with any other resource type.

All ids in the example are ``restricted-client``. The AccessPolicyDefinition and the AccessPolicy are separate resources, and they live on different endpoints:

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Resource
     - Endpoint
     - Created with a token that
   * - ``AccessPolicyDefinition``
     - ``[base]/administration``
     - needs no SMART scope (see the note below)
   * - ``Device``
     - ``[base]``
     - may write ``Device`` resources, for example with ``system/Device.u``
   * - ``AccessPolicy``
     - ``[base]``
     - has ``system/AccessPolicy.*`` (or the v2 equivalent, e.g. ``system/AccessPolicy.cruds``) and no ``fhirUser`` claim

.. note::

    Requests on the :ref:`administration_api` are not subject to SMART on FHIR authorization, so keep that endpoint reachable by administrators only, for example with the ``Administration.AllowedNetworks`` setting. Resource types that live in the administration database (for example ``AccessPolicyDefinition``, ``StructureDefinition`` and ``Subscription``) are therefore not subject to the resource type restrictions of an AccessPolicyDefinition. The restrictions in this example apply to the resources on the main endpoint.

1. Add the ``fhirUser`` claim to the token of the backend client

Configure the client in the authorization server so that its access tokens carry the claim ``fhirUser`` with the value ``Device/restricted-client``. In Firely Auth this is a client claim, in the ``ClientClaims`` of the client in :ref:`firely_auth_settings`:

.. code-block:: json

    {
        "ClientId": "restricted-client",
        "ClientType": "BackendService",
        "AllowedGrantTypes": ["client_credentials"],
        "ClientClaims": [
            { "Name": "fhirUser", "Value": "Device/restricted-client" }
        ],
        "ClientClaimPrefix": ""
    }

Only the settings that matter for this example are shown. Keep the other settings of the client (secrets, allowed scopes and so on) as you would for any backend client. Allow the client the scopes that it may need at most, for example ``system/*.cruds``: the AccessPolicy narrows these down afterwards. Note that:

* Firely Auth requires a ``fhirUser`` client claim to point to a ``Device`` (since Firely Auth 4.3.0).
* ``ClientClaimPrefix`` must be empty or left out. If a prefix is set, Firely Auth puts it in front of the name of every client claim, so the token contains ``<prefix>fhirUser`` instead of ``fhirUser`` and Firely Server does not recognize it.
* Firely Server compares the claim with ``AccessPolicy.subject.reference`` as a string, so use the same ``Device/restricted-client`` in all steps. The base URL of the claim is ignored, but the resource type and the id must be equal.

.. warning::

    From the moment the token has this claim, the client is restricted: with ``EnforceAccessPolicies`` enabled (the default), a token with a ``fhirUser`` claim of type ``Device`` and a system-level scope is refused with ``401 Unauthorized`` until at least one AccessPolicy is bound to that Device (see :ref:`system_level_scopes`). Create the AccessPolicy (step 4) before the client starts to use Firely Server, or accept that its requests fail in the meantime.

2. Create the AccessPolicyDefinition on the administration endpoint

.. code-block:: http

    PUT [base]/administration/AccessPolicyDefinition/restricted-client HTTP/1.1
    Content-Type: application/fhir+json

.. code-block:: json

    {
        "resourceType": "AccessPolicyDefinition",
        "id": "restricted-client",
        "url": "https://fire.ly/fhir/AccessPolicyDefinition/restricted-client",
        "version": "1.0.0",
        "name": "RestrictedClient",
        "status": "active",
        "policy": [
            {
                "type": {
                    "system": "https://fire.ly/fhir/CodeSystem/AccessPolicyType",
                    "code": "smart-v2"
                },
                "restriction": [
                    "system/Patient.rs",
                    "system/Observation.crus",
                    "system/Encounter.r",
                    "system/ClaimResponse.rs"
                ]
            }
        ]
    }

Every entry is a SMART on FHIR v2 scope, with the interactions in the order ``c``, ``r``, ``u``, ``d``, ``s``:

* ``system/Patient.rs``: read and search Patients.
* ``system/Observation.crus``: create, read, update and search Observations. Deleting an Observation is not allowed.
* ``system/Encounter.r``: read Encounters by id. Searching for Encounters is not allowed.
* ``system/ClaimResponse.rs``: read and search ClaimResponses.

The effective permissions of a request are the scopes in the token intersected with the restrictions of the policy, as in the table of filter logic examples above. A resource type or interaction that is not listed in the restrictions is not granted, whatever the token says: the request is refused with ``403 Forbidden``. A policy can also hold ``smart-v1`` restrictions (``system/Patient.read``) next to the v2 ones, if the tokens of the client use v1 scopes.

3. Create the Device on the main endpoint

.. code-block:: http

    PUT [base]/Device/restricted-client HTTP/1.1
    Content-Type: application/fhir+json

.. code-block:: json

    {
        "resourceType": "Device",
        "id": "restricted-client",
        "status": "active",
        "deviceName": [
            {
                "name": "Restricted backend client",
                "type": "user-friendly-name"
            }
        ]
    }

Firely Server does not need this Device to enforce the AccessPolicy: the policy is bound through the ``fhirUser`` claim of the token. Firely Auth does look the Device up when you save the client, and warns if it can't find it, so creating it keeps the client form free of warnings.

4. Create the AccessPolicy that binds the Device to the AccessPolicyDefinition

.. code-block:: http

    PUT [base]/AccessPolicy/restricted-client HTTP/1.1
    Content-Type: application/fhir+json

.. code-block:: json

    {
        "resourceType": "AccessPolicy",
        "id": "restricted-client",
        "instantiatesCanonical": "https://fire.ly/fhir/AccessPolicyDefinition/restricted-client",
        "subject": [
            { "reference": "Device/restricted-client" }
        ]
    }

.. important::

    The token for this request must contain the scope ``system/AccessPolicy.*`` (or, in SMART v2 syntax, a scope that includes the interaction you need, such as ``system/AccessPolicy.cruds``), and it must not contain a ``fhirUser`` claim. Use a separate administrative client for this, not the ``restricted-client`` itself. See the notes with the first example on this page.

``instantiatesCanonical`` must be equal to the ``url`` of the AccessPolicyDefinition from step 2.

5. Test the requests

Request an access token for the client with the client credentials flow, for example with the scope ``system/*.cruds``, and check that the limits of the definition are enforced. Given that the resources exist, the requests below should give these results:

.. list-table::
   :header-rows: 1
   :widths: 50 15 35

   * - Request
     - Result
     - Why
   * - ``GET [base]/Patient/x``
     - 200
     - ``system/Patient.rs`` allows reading
   * - ``DELETE [base]/Patient/x``
     - 403
     - ``d`` is not in ``system/Patient.rs``
   * - ``POST [base]/Observation``
     - 201
     - ``system/Observation.crus`` allows creating
   * - ``DELETE [base]/Observation/y``
     - 403
     - ``d`` is not in ``system/Observation.crus``
   * - ``GET [base]/Encounter/z``
     - 200
     - ``system/Encounter.r`` allows reading
   * - ``POST [base]/Encounter``
     - 403
     - ``c`` is not in ``system/Encounter.r``
   * - ``GET [base]/Condition``
     - 403
     - no restriction for ``Condition``, so the client has no access to it

A token without a ``fhirUser`` claim skips the AccessPolicies altogether and gets the scopes in the token unfiltered. Let the authorization server add the claim to every token of the restricted client, as in step 1, instead of relying on the client to send it.

Search capabilities:
^^^^^^^^^^^^^^^^^^^^
The ``restriction`` for ``type.code = "smart-v2"`` support search capabilites, and placeholders within that search statement. The placeholder will have the following format: ``#placeholder#``, and will be replaced by a claim with the same name of the placeholder that is provided in the authorization token. If the placeholder claim is not provided, it will result in a unauthorized result. Example restrictions:

* ``user/Observation.rs?category=laboratory``: the user is allowed to read and search Observation resources with a category element containing the code "laboratory". When the scope ``user/Observation.rs`` was requested in the authorization, the search filter will get added to read/search queries.
* ``system/Patient.rs?_has:Group:member:identifier=#tenant#``: there must be a claim in the authorization code called ``tenant``, and the value of this claim will replace the ``#tenant#`` placeholder in the restriction. In this case the client can only read/search ``Patients`` who are in the ``Group`` with the identifier specified in the ``tenant`` claim.
