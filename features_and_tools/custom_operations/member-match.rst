.. _member-match:

HRex Member Match - $member-match
=================================

.. note::

  The features described on this page are available in the following :ref:`Firely Server editions <vonk_overview>`:

  * Firely Prior Authorization - 🇺🇸

The HRex Member Match operation is used to find the identifier of a member of a health plan, with the member's demographic and coverage information as input.
The retrieved identifier can then be used to perform subsequent queries and operations on the data that the health plan holds for this member.

The operation is defined as part of the `Da Vinci Health Record Exchange (HRex) Implementation Guide <https://hl7.org/fhir/us/davinci-hrex>`_ in coordination with the `Da Vinci Payer Data Exchange Implementation Guide <https://hl7.org/fhir/us/davinci-pdex/>`_. See :ref:`davinci_pdex_ig` for supported versions.

.. note::

   The HRex Implementation Guide is published for FHIR R4 only, so ``$member-match`` is
   available on R4 endpoints only. On an endpoint of another FHIR release it is neither
   advertised in the CapabilityStatement nor routed.

Matching algorithm
------------------

The Patient and Coverage resources that are input parameters to the operation, have search parameters defined on them.
Firely Server will match the Patient and Coverage resources based on all elements that have any of these search parameters defined on them.
E.g. if Patient.name.family is provided, the operation will match on the Patient.family and Patient.name search parameters.

This means that the more elements are included in these resources, the less likely it is to find any exact match.
If too little elements are included, multiple members may match, which will result in a ``422 Unprocessable Entity`` response.
Therefore clients are advised to exclude elements that are commonly not stable across different records, e.g. Patient.address.

For the matching the default behavior of FHIR Search is used. Most importantly strings are matched on a case-insensitive left-match ('starts-with').

If the setting ``IsDemographicOnlyMatchAllowed`` is set to ``false`` (the default), the operation requires an identifier element to be present on either the Patient or Coverage resource, so it can match on that.

Deviations
----------

The following deviations from the specification were made:

#. The ``Consent`` parameter is not required by Firely Server.
    In version 1.1.0 of the IG this parameter is not required in the profile anymore either.

Consent
-------

If the ``Consent`` parameter is present, Firely Server checks it before it tries to match the member. If one of the checks below fails, the operation returns ``422 Unprocessable Entity`` with an OperationOutcome that names the failed check. Apart from these checks, the Consent does not affect the match, and it is not stored.

The Consent must have:

* ``status`` ``active``;
* a ``scope`` coding ``http://terminology.hl7.org/CodeSystem/consentscope|patient-privacy``;
* a ``category`` coding ``http://terminology.hl7.org/CodeSystem/v3-ActCode|IDSCL``;
* a ``patient`` and a ``performer`` that both reference the ``MemberPatient`` parameter as ``Patient/<id>``, with ``<id>`` the ``id`` of that Patient resource;
* a ``policy`` with ``uri`` ``http://hl7.org/fhir/us/davinci-hrex/StructureDefinition-hrex-consent.html#sensitive``. A Consent with only the ``#regular`` policy, which excludes sensitive data, is rejected;
* a ``provision`` with ``type`` ``permit``;
* ``provision.actor`` roles with the codings ``http://terminology.hl7.org/CodeSystem/provenance-participant-type|performer`` and ``http://terminology.hl7.org/CodeSystem/v3-ParticipationType|IRCP``;
* a ``provision.action`` coding ``http://terminology.hl7.org/CodeSystem/consentaction|disclose``.
    
Configuration
-------------

Enable the $member-match operation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Enabling the operation requires a few steps. If the operation is enabled correctly, it will be listed in the CapabilityStatement with its canonical url: ``http://hl7.org/fhir/us/davinci-hrex/OperationDefinition/member-match``.

Check the license
~~~~~~~~~~~~~~~~~

The ``$member-match`` requires the license token ``http://fire.ly/vonk/plugins/member-match`` to be present in the license file.
If you do not have this license token, please contact `Firely <https://fire.ly/contact>`_.

Include the plugin in the pipeline
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the ``PipelineOptions`` section of the :ref:`appsettings <configure_appsettings>`, add the namespace of the plugin:

.. code-block:: JavaScript

    "PipelineOptions": {
        "PluginDirectory": "./plugins",
        "Branches": [
          {
            "Path": "/",
            "Include": [
              // ...
              "Vonk.Plugin.MemberMatch",
            ],
            "Exclude": [
              // ...
            ]
          }, // ...etc...

Check that the operation is listed as supported
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``$member-match`` should be listed in the ``Operations`` section of the :ref:`appsettings <disable_interactions>`.
That is by default the case, but if you have previously overridden this section, you need to make sure that the operation is listed there.

Set the options for the operation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The operation has a single option that can be set in the :ref:`appsettings <configure_appsettings>`:

.. code-block:: json

    "MemberMatch": {
        "IsDemographicOnlyMatchAllowed": false // true/false, default is false
    }

If this setting is set to ``true``, the operation will allow for a match based on demographic information only.
Otherwise (by default) the operation requires an identifier element in either the Patient or Coverage resource parameter.

Authorization
^^^^^^^^^^^^^

With :ref:`SMART on FHIR authorization <feature_accesscontrol>` enabled, a client calls ``$member-match`` with the operation scope
``http://hl7.org/fhir/us/davinci-hrex/OperationDefinition/member-match``. That is the scope that the Da Vinci PDex
Implementation Guide proposes for the operation. Firely Server sets it by default in the ``Operations`` section of the
:ref:`appsettings <disable_interactions>`:

.. code-block:: json

    "Operations": {
        "$member-match": {
            "Name": "$member-match",
            "Level": [ "Type" ],
            "Enabled": true,
            "OperationScope": "http://hl7.org/fhir/us/davinci-hrex/OperationDefinition/member-match",
            "RequireAuthorization": "WhenAuthEnabled",
            "RequireTenant": "WhenTenancyEnabled"
        }
    }

A token without the operation scope is refused with ``403 Forbidden``. The operation scope is enough to run the match:
the client needs no read scopes on ``Patient`` or ``Coverage``. Do not give a client ``system/Patient.rs`` or
``system/Coverage.rs`` only to call ``$member-match``, because those scopes let it read every member directly.
The match is still limited:

* to the tenant of the request, with :ref:`virtual tenants <feature_multitenancy>`, unless ``RequireTenant`` of
  ``$member-match`` is set to ``Never``;
* to the patient compartment of the token, if the token has patient-level scopes.

An :ref:`AccessPolicy <feature_accesscontrol_permissions>` does not limit the match. An AccessPolicy restricts the read
scopes of a client, and the match uses none. Give the operation scope only to clients that may match any member.

With ``EnforceAccessPolicies`` enabled, a client whose ``fhirUser`` claim is a ``Device`` must be bound to at least one
AccessPolicy to use the operation scope, as it must be for system-level scopes. Without one, the request is refused with
``401 Unauthorized``.

For example, bind a payer client with the ``fhirUser`` claim ``Device/payer-abc`` to an AccessPolicyDefinition in the
administration endpoint:

.. code-block:: http

    PUT [firely-server-base]/administration/AccessPolicyDefinition/PayerToPayerClients HTTP/1.1
    Content-Type: application/fhir+json

.. code-block:: json

    {
        "resourceType": "AccessPolicyDefinition",
        "id": "PayerToPayerClients",
        "url": "[firely-server-base]/administration/AccessPolicyDefinition/PayerToPayerClients",
        "status": "active",
        "policy": [{
            "type": { "coding": [{ "code": "smart-v2" }] },
            "restriction": ["system/Organization.rs"]
        }]
    }

.. code-block:: http

    PUT [firely-server-base]/AccessPolicy/payer-abc HTTP/1.1
    Content-Type: application/fhir+json

.. code-block:: json

    {
        "resourceType": "AccessPolicy",
        "id": "payer-abc",
        "subject": [{ "reference": "Device/payer-abc" }],
        "instantiatesCanonical": ["[firely-server-base]/administration/AccessPolicyDefinition/PayerToPayerClients"]
    }

The ``restriction`` of the AccessPolicyDefinition limits only the read scopes in the client's token. It does not change
which members ``$member-match`` can match. A token with only the operation scope reads nothing, whatever the
restriction allows. Choose a restriction that fits the other requests of the client.

If you remove ``OperationScope`` from the configuration of ``$member-match``, the match runs with the read scopes of the
client instead. The client then needs read scopes on ``Patient`` and ``Coverage``, and is matched only against the
Patients and Coverages those scopes let it read.
