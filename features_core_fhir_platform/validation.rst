.. _feature_prevalidation:

Validating FHIR resources
=========================

.. note::

  The features described on this page are available in **all** :ref:`Firely Server editions <vonk_overview>`.

You can have Firely Server validate all resources that are sent in for create or update. The setting to do that is like this:
::

  "Validation": {
    "Parsing": "Permissive", // Permissive / Strict
    "Level": "Core", // Off / Core / Full - default: Core
    "FixInvalidPrimitiveTypes": true, // true / false - If true, invalid primitive types are fixed to the correct type where possible. If set to false, invalid primitive types are always returned as an error.
    "AllowedProfiles": 
    [
        "http://hl7.org/fhir/StructureDefinition/daf-patient", 
        "http://hl7.org/fhir/StructureDefinition/daf-allergyintolerance"
    ],
    "AdvisorRules": ""
  },

Parsing
-------

Every incoming resource - xml or json - has to be syntactically correct. That is not configurable.

Beyond that, you can choose between Permissive or Strict parsing. Permissive allows for:

* empty elements (not having any value, child elements or extensions)
* the fhir_comments element
* errors in the xhtml of the Narrative
* json specific:
   * array with a single value instead of just a value, or vice versa (json specific)
      
* xml specific:
   * repeating elements interleaved with other elements
   * elements out of order 
   * mis-representation (element instead of attribute etc.)

------

Overview all validation rules
-----------------------------

You can choose the level of validation:

* Off: no validation is performed.
* Core (default): the resource is validated against the core definition of the resource type.
* Full: the resource is validated against the core definition of the resource type and against any profiles in its ``meta.profile`` element.
  
If validation is set to ``Full`` the following validation rules will be checked:

+-------------------------------+---------------------------------------------------------------+
| Validation Rule               | Description                                                   |
+===============================+===============================================================+
| BindingValidator              | Validates that a coded value exists in the bound ValueSet     |
+-------------------------------+---------------------------------------------------------------+
| CanonicalValidator            | Ensures a ‘canonical’ type is an absolute URI or fragment     |
+-------------------------------+---------------------------------------------------------------+
| CardinalityValidator          | Verifies element occurrences match defined cardinality        |
+-------------------------------+---------------------------------------------------------------+
| ExtensionContextValidator     | Ensures an extension is used in its allowed context           |
+-------------------------------+---------------------------------------------------------------+
| FhirPathValidator             | Validates resource fields against FHIRPath expressions        |
+-------------------------------+---------------------------------------------------------------+
| FhirStringValidator           | Checks that a FHIR ‘string’ is not empty                      |
+-------------------------------+---------------------------------------------------------------+
| FhirTypeLabelValidator        | Validates that instance type matches the declared label       |
+-------------------------------+---------------------------------------------------------------+
| FhirUriValidator              | Ensures element value is a valid URI when serialized          |
+-------------------------------+---------------------------------------------------------------+
| FixedValidator                | Checks that an element has the required fixed value           |
+-------------------------------+---------------------------------------------------------------+
| MaxLengthValidator            | Enforces the maximum allowed string length                    |
+-------------------------------+---------------------------------------------------------------+
| MinMaxValueValidator          | Validates numeric or primitive values against min/max limits  |
+-------------------------------+---------------------------------------------------------------+
| PatternValidator              | Validates element value against a defined pattern             |
+-------------------------------+---------------------------------------------------------------+
| RegExValidator                | Checks element value against a regular expression             |
+-------------------------------+---------------------------------------------------------------+
| ReferencedInstanceValidator   | Resolves and validates referenced resources                   |
+-------------------------------+---------------------------------------------------------------+
| SchemaReferenceValidator      | Validates element using its referenced schema                 |
+-------------------------------+---------------------------------------------------------------+
| SliceValidator                | Validates element against slice constraints                   |
+-------------------------------+---------------------------------------------------------------+
| FhirEle1Validator             | Requires element to have a value or children                  |
+-------------------------------+---------------------------------------------------------------+
| FhirExt1Validator             | Requires element to have a value or extension                 |
+-------------------------------+---------------------------------------------------------------+
| FhirTxt1Validator             | Validates that narrative contains valid HTML                  |
+-------------------------------+---------------------------------------------------------------+
| FhirTxt2Validator             | Ensures narrative is not whitespace-only                      |
+-------------------------------+---------------------------------------------------------------+
| ChildrenValidator             | Applies validation rules to child elements                    |
+-------------------------------+---------------------------------------------------------------+
| DataTypeSchema /              | Validates against data type, resource, or extension schema    |
| ResourceSchema /              |                                                               |
| ExtensionSchema               |                                                               |
+-------------------------------+---------------------------------------------------------------+

------

.. _feature_fix_invalid_primitive_types:

Fixing invalid primitive types
------------------------------

By default, Firely Server will attempt to fix invalid primitive types (e.g. convert string "65" to integer 65) and log a warning for each coerced value. This behavior can be disabled via ``Validation:FixInvalidPrimitiveTypes``. Coercing each invalid input does have a performance cost, so take this into account when choosing to keep the setting enabled.

------

.. _feature_validation:

Validation - $validate
----------------------

.. note::

  The features described on this page are available in **all** :ref:`Firely Server editions <vonk_overview>`.

The ``$validate`` operation validates a resource against the FHIR base specification and,
optionally, against a specific profile. In FHIR, ``$validate`` is defined as a standard
operation on ``Resource``.

Firely Server supports calling ``$validate`` at three interaction levels:

#. :ref:`feature_validation_system`
#. :ref:`feature_validation_type`
#. :ref:`feature_validation_instance`

In addition, Firely Server can validate incoming resources automatically and can restrict that validation
to specific profiles. See :ref:`feature_prevalidation`.

In all cases, Firely Server must have access to all relevant StructureDefinition resources and related conformance resources. To make them available for validation, upload them to Firely Server's administration database. See :ref:`feature_validation_pre`.

.. note::

    The very first validation call will take a considerable amount of time, typically around 5 seconds. This is because Firely Server maintains a cache of validation information, and on the first call that cache is still empty.
    Subsequent calls are much faster.

Overview
^^^^^^^^

**Operation name**
  ``$validate``

**FHIR specification**
  https://www.hl7.org/fhir/resource-operation-validate.html


**OperationDefinition**
  ``http://hl7.org/fhir/OperationDefinition/Resource-validate``


**Scope**
  - Invocation level: ``system`` / ``type`` / ``instance``
  - Supported resource type(s): any
  - Idempotent: ``yes``
  - Affects server state: ``no``

**HTTP methods**
  - ``POST`` (system and type level)
  - ``GET`` (instance level)

Configuration
^^^^^^^^^^^^^

The ``$validate`` operation is provided by the
``Vonk.Plugin.Operations.Validation`` namespace.

You can enable or disable this operation by including or excluding this namespace
in the Firely Server pipeline options. For more information about configuring available plugins in the pipeline options,
see :ref:`vonk_available_plugins`.

Most of the validation settings described in :ref:`feature_prevalidation` also apply to
the ``$validate`` operation. You can use them to:

- adjust the strictness of parsing by configuring ``Validation:Parsing``
- suppress, override, or selectively apply validation rules using
  ``Validation:AdvisorRules``

``Validation:Level`` does not apply to ``$validate``: the operation always validates at the ``Full`` level, against the core definition of the resource type and against the profiles in ``meta.profile`` or in the ``profile`` parameter.
``Validation:Level`` only controls the validation of resources that are sent in for create or update.

Input parameters
~~~~~~~~~~~~~~~~

The following input parameters are supported for the ``$validate`` operation.

+-------------------------+-----------+-------------------------+-------------+--------------------------------+
| Parameter               | Supported | Type                    | Cardinality | Additional Notes               |
+=========================+===========+=========================+=============+================================+
| ``resource``            | ✅        | Resource                | 0..1        | The resource to validate.      |
|                         |           |                         |             | Required when using a          |
|                         |           |                         |             | ``Parameters`` resource as     |
|                         |           |                         |             | input.                         |
+-------------------------+-----------+-------------------------+-------------+--------------------------------+
| ``profile``             | ✅        | uri                     | 0..1        | Canonical URL of the           |
|                         |           |                         |             | ``StructureDefinition`` to     |
|                         |           |                         |             | validate against. If omitted,  |
|                         |           |                         |             | validation is performed        |
|                         |           |                         |             | against the base profile and   |
|                         |           |                         |             | any profiles in                |
|                         |           |                         |             | ``meta.profile``. In a         |
|                         |           |                         |             | ``Parameters`` body, pass it   |
|                         |           |                         |             | as ``valueUri``. A             |
|                         |           |                         |             | ``valueCanonical`` is          |
|                         |           |                         |             | rejected.                      |
+-------------------------+-----------+-------------------------+-------------+--------------------------------+
| ``mode``                | ❌        | code                    | 0..1        | Validation mode as defined by  |
|                         |           |                         |             | the FHIR specification         |
|                         |           |                         |             | (``create``, ``update``,       |
|                         |           |                         |             | ``delete``). Indicates how the |
|                         |           |                         |             | resource is intended to be     |
|                         |           |                         |             | used and influences validation |
|                         |           |                         |             | rules.                         |
+-------------------------+-----------+-------------------------+-------------+--------------------------------+
| ``usageContext``        | ❌        | UsageContext            | 0..*        | Indicates the implementation   |
|                         |           |                         |             | context for validation and may |
|                         |           |                         |             | influence additional bindings. |
+-------------------------+-----------+-------------------------+-------------+--------------------------------+

Output parameters
~~~~~~~~~~~~~~~~~

The ``$validate`` operation returns an ``OperationOutcome`` resource describing the validation result.

+-------------------------+-------------------------+-------------+--------------------------------+
| Parameter               | Type                    | Cardinality | Description                    |
+=========================+=========================+=============+================================+
| ``return``              | OperationOutcome        | 1..1        | The outcome of the validation. |
|                         |                         |             | Contains validation issues     |
|                         |                         |             | such as errors, warnings, and  |
|                         |                         |             | informational messages.        |
+-------------------------+-------------------------+-------------+--------------------------------+

When to use this operation
^^^^^^^^^^^^^^^^^^^^^^^^^^

Use ``$validate`` when you want to:

- check whether a resource is valid against the FHIR base rules;
- validate a resource against a specific profile before storing or forwarding it;
- validate a resource already stored in Firely Server;
- troubleshoot conformance problems with resources or bundles during development time.

.. _feature_validation_system:

Validate on the system level
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block::

   POST <firely_server_endpoint>/$validate[?profile=<canonical-url-of-structuredefinition>]


Use the system-level form when Firely Server should validate the submitted resource without
inferring the resource type from the request URL.

There are two ways to call ``$validate`` on the system level:

#. Submit a Resource or a Bundle as the request body, optionally with a ``profile`` query parameter.
#. Submit a ``Parameters`` resource as the request body with:

   - a ``resource`` parameter containing the resource to validate;
   - optionally, a ``profile`` parameter containing the profile canonical URL.

In both cases the request must have a Content-Type header matching the format of the body (``application/fhir+json`` or ``application/fhir+xml``).

If you do not specify a ``profile`` parameter, Firely Server validates the resource against:

- the base profile from the FHIR specification;
- any profiles listed in ``meta.profile``.

At the system level, Firely Server does **not** assume a specific resource type from the URL.

Example request with a ``Parameters`` body:

.. code-block::

   POST <firely_server_endpoint>/$validate

.. code-block::

   {
     "resourceType": "Parameters",
     "parameter": [
       {
         "name": "resource",
         "resource": {
           "resourceType": "Patient",
           [...]
         }
       },
       {
         "name": "profile",
         "valueUri": "https://example.org/fhir/StructureDefinition/MyPatientProfile"
       }
     ]
   }

Example request with a ``Resource`` body:

.. code-block::

   POST <firely_server_endpoint>/$validate?profile=https://example.org/fhir/StructureDefinition/MyPatientProfile

.. code-block::

   {
    "resourceType": "Patient",
    [...]
   }

.. _feature_validation_type:

Validate on the ResourceType level
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block::

   POST <firely_server_endpoint>/<resourcetype>/$validate[?profile=<canonical-url-of-structuredefinition>]

At the type level, Firely Server verifies that the submitted resource type matches the
``<resourcetype>`` in the request URL.

.. _feature_validation_instance:

Validate an instance from the database
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block::

   GET / POST <firely_server_endpoint>/<resourcetype>/<id>/$validate[?profile=<canonical-url-of-structuredefinition>]

At this level, Firely Server validates a stored resource. The optional ``profile`` parameter
can be used to validate against a specific profile.

.. _feature_validation_pre:

Precondition
^^^^^^^^^^^^

Firely Server must be aware of all the StructureDefinitions referenced directly via parameter or indirectly by a profile in ``meta.profile``. Refer to the :ref:`conformance` for more information.

Special considerations
^^^^^^^^^^^^^^^^^^^^^^

.. warning::

   When validating a ``Parameters`` resource, the request is inherently ambiguous,
   because the ``$validate`` operation itself also accepts a ``Parameters`` resource
   as input.

   To avoid this ambiguity, the ``Parameters`` resource to be validated **must be
   wrapped inside another ``Parameters`` resource**, using the ``resource`` parameter.

   In other words, the outer ``Parameters`` resource represents the operation input,
   while the inner ``Parameters`` resource is the actual resource being validated.

Example:

.. code-block:: json

   {
     "resourceType": "Parameters",
     "parameter": [
       {
         "name": "resource",
         "resource": {
           "resourceType": "Parameters",
           "parameter": [
             {
               "name": "example",
               "valueString": "test"
             }
           ]
         }
       }
     ]
   }

.. _`$validate`: http://www.hl7.org/implement/standards/fhir/resource-operations.html#validate

------

.. _feature_advancedvalidation:

Advanced Validation
-------------------

.. note::

  The features described in this section are available in the following :ref:`Firely Server editions <vonk_overview>`:

  * Firely Scale - 🌍 / 🇺🇸
  * Firely Prior Authorization - 🇺🇸

In the Firely Server editions mentioned above, Firely Server will execute additional advanced validation rules which are defined on top of the core FHIR specification for more quality control.

If validation is set to ``Full`` the following validation rules will be checked by default:

+--------------------------------+--------------------------------------------------------------------+
| Validation Rule                | Description                                                        |
+================================+====================================================================+
| ElementDefinitionValidator     | Validates ElementDefinition paths for: illegal characters, length  |
|                                | (max 64 chars), correct casing (first part uppercase, others       |
|                                | lowercase), polymorphic paths ending with [x] (R4+), and type      |
|                                | compatibility of fixed, pattern, example, minValue, maxValue with  |
|                                | element types                                                      |
+--------------------------------+--------------------------------------------------------------------+
| StructureDefinitionValidator   | Validates StructureDefinition for: unique invariant keys across    |
|                                | element definitions, proper slicing on repeating or choice         |
|                                | elements only                                                      |
+--------------------------------+--------------------------------------------------------------------+
| QuestionnaireResponseValidator | Comprehensive validation of QuestionnaireResponse against          |
|                                | Questionnaire including: item ordering, required items, enableWhen |
|                                | conditions, answer types and constraints, ValueSet bindings,       |
|                                | repeating questions, maxLength/minLength/minValue/maxValue/        |
|                                | maxDecimalPlaces/regex constraints, and targetConstraint           |
|                                | extensions. Warns on retired Questionnaire usage                   |
|                                | Also warns when an item's text differs from the Questionnaire      |
+--------------------------------+--------------------------------------------------------------------+
| MinLengthValidator             | Enforces minimum string length constraints (used by                |
|                                | QuestionnaireResponseValidator when minLength extension is         |
|                                | present, but can be used standalone)                               |
+--------------------------------+--------------------------------------------------------------------+
| MaxDecimalPlacesValidator      | Enforces maximum decimal places for numeric values (used by        |
|                                | QuestionnaireResponseValidator when maxDecimalPlaces extension is  |
|                                | present, but can be used standalone)                               |
+--------------------------------+--------------------------------------------------------------------+
| DocumentBundleValidator        | Validates that all resources referenced by the ``Composition``     |
|                                | of a document ``Bundle`` are included in that bundle, as required  |
|                                | by the `FHIR documents specification                               |
|                                | <https://hl7.org/fhir/documents.html#content>`_. Checks            |
|                                | references on ``Composition.subject``, ``Composition.encounter``,  |
|                                | ``Composition.author``, ``Composition.custodian``,                 |
|                                | ``Composition.attester.party``, and all ``Composition.section``    |
|                                | references (``author``, ``focus``, ``entry``) recursively.         |
|                                | Compatible with FHIR STU3 and later (STU3 section fields           |
|                                | ``author``/``focus`` are gracefully ignored when absent).          |
+--------------------------------+--------------------------------------------------------------------+

------

.. _feature_advisor_rules:

Filter validation outcome based on advisor rules
------------------------------------------------

.. note::

  This feature is currently in beta and is subject to change in future releases.

.. note::

  The features described in this section are available in the following :ref:`Firely Server editions <vonk_overview>`:

  * Firely Scale - 🌍 / 🇺🇸
  * Firely Prior Authorization - 🇺🇸

Firely Server’s validator includes a powerful Advisor Rules system that enables users to dynamically customize validation behavior. 
Central to this system is the concept of filtering, which allows targeting specific validation issues or rule types based on precise criteria.

Filtering allows for:

  * Applying custom validation behavior (e.g., override severity, suppress issues, skip rules) only when specific conditions are met
  * Controlling the scope of your rules by narrowing them to targeted elements, structures, codes, or messages
  * Combining multiple filters for granular validation strategies

Configuration
^^^^^^^^^^^^^

The ``AdvisorRules`` setting in the ``Validation`` section of the appsettings allows to declaratively control how FHIR validation behaves at runtime.
``AdvisorRules`` must be provided as an escaped, JSON-encoded FHIR ``Parameters`` resource. The advisor rules are applied for all validation operations in Firely Server (i.e. $validate and pre-validation).

Rules Structure (Post-Processing)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Each rule within the ``Parameters`` resource is defined as a ``parameter`` element of a specific type,
which can be further configured using nested ``part`` elements. The following rule types are used for
post-processing of the validation result:

- ``override`` – Changes the severity of specific validation issues in the final ``OperationOutcome``
- ``suppress`` – Removes matching issues entirely from the final ``OperationOutcome``

These rules do **not** influence the core validation logic, but apply only after validation has completed.

Override Rule
^^^^^^^^^^^^^

The ``override`` rule allows you to change the severity level of a validation issue **after** it has been generated
by the validator. This is a post-processing operation that rewrites the final ``OperationOutcome`` without altering
the validation logic itself.

This rule is useful when you want to:

- Downgrade known issues (e.g., from ``error`` to ``warning``)
- Upgrade certain messages (e.g., from ``information`` to ``fatal``)
- Mark ignorable issues as ``success``

Each ``override`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "override",
    "part": [
      { "name": "<filter-type>", "valueString": "<match-value>" },
      { "name": "severity", "valueString": "<new-severity>" }
    ]
  }

Fields:

- ``filter-type``: One of the following:

  - ``code`` – Match on the validation issue code (e.g., ``6007``)
  - ``message`` – Match on the human-readable issue text. Matches the start of the message, unless ``match-value``
    starts with ``^``, in which case it is a regular expression matched against the message.
  - ``location`` – Match on the issue's path found in the ``expression`` field of the validation ``OperationOutcome``; this uses a prefix match (``startswith``), and you can use an asterisk (``*``) suffix to include child elements.
- ``match-value``: The value to match for the selected filter
- ``severity``: The new severity value to apply. Must be one of:

  - ``success``, ``information``, ``warning``, ``error``, ``fatal``

Suppress Rule
^^^^^^^^^^^^^

The ``suppress`` rule allows you to **remove specific validation issues** from the final ``OperationOutcome``.

This is useful when:

- You want to silence known or accepted validation deviations
- You want to reduce noise in the output for downstream systems
- You need to phase in conformance requirements without breaking clients

Each ``suppress`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "suppress",
    "part": [
      { "name": "<filter-type>", "valueString": "<match-value>" }
    ]
  }

Fields:

- ``filter-type``: One of the following:

  - ``code`` – Match on the validation issue code (e.g., ``8000``)
  - ``message`` – Match on the start of the issue's text, unless ``match-value`` starts with ``^``, in which case it
    is a regular expression matched against the message.
  - ``location`` – Match on the issue's path found in the ``expression`` field of the validation ``OperationOutcome``; uses a **prefix match**, and may include an asterisk (``*``) to match children
- ``match-value``: The value to compare for filtering

Element Rule
^^^^^^^^^^^^

The ``element`` rule in Advisor Rules allows you to selectively apply specific types of validation
checks on a given FHIR element path while skipping all other validation. This is useful when you want to fine-tune which rule types are enforced
on certain parts of a resource.

Each ``element`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "element",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "path", "valueString": "<element-path>" }
            ]
          },
          { "name": "options", "valueString": "<rule-type>" }
        ]
      }
    ]
  }

Fields:

- ``path``: The FHIR path to the element to be filtered. Note that child elements are not automatically assessed, you can use a trailing asterisk (``*``) to include child elements.
- ``options``: The types of rules to apply. You can include one or more of the following:

  - ``cardinality`` – Enforces min/max occurrence constraints
  - ``invariant`` – Evaluates invariants defined in StructureDefinition (e.g., ``ele-1``, ``dom-3``)
  - ``fixed`` – Validates fixed or pattern values defined on the element

Contained Rule
^^^^^^^^^^^^^^

The ``contained`` rule allows you to skip validation for specific contained resources within a parent resource.
Each ``contained`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "contained",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "id", "valueString": "<contained-resource-id>" },
              { "name": "kind", "valueString": "<contained-kind>" }
            ]
          },
          { "name": "options", "valueString": "<option>" }
        ]
      }
    ]
  }

Fields:

- ``id``: The local ID of the contained resource (e.g., ``test-id`` for ``#test-id``).
- ``kind``: The containment type. Typical values include:

  - ``contained`` – Standard contained resources (using ``#id`` references)
  - ``bundled`` – Contained-like entries that appear in a ``Bundle.entry`` context
  - ``parameters`` - Entries that appear in a ``Parameters.resource`` context
  - ``outcome`` - Subset of ``contained``, only works on contained resources inside ``OperationOutcome``
- ``options``: The action to take. Currently, the supported value is:

  - ``skip`` – Skip validation for the matching contained resource

Invariant Rule
^^^^^^^^^^^^^^

The ``invariant`` rule allows you to selectively enable, disable, or reclassify specific **invariants**
declared in a StructureDefinition.

This rule is useful when you want to:

- Demote strict invariants to warnings instead of errors
- Disable specific invariants temporarily for compatibility reasons
- Customize validation behavior on a per-resource-type and per-invariant basis

Each ``invariant`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "invariant",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "structure", "valueString": "<resource-structure-uri>" },
              { "name": "key", "valueString": "<invariant-key>" }
            ]
          },
          { "name": "options", "valueString": "<option>" }
        ]
      }
    ]
  }

Fields:

- ``structure``: The canonical URI of the resource or profile to which the invariant applies (e.g., ``http://hl7.org/fhir/StructureDefinition/Patient``)
- ``key``: The invariant key, as defined in the StructureDefinition (e.g., ``dom-3``, ``ele-1``)
- ``options``: One or more of the following:

  - ``warning`` – Demote this invariant to a warning
  - ``error`` – Promote or preserve this invariant as an error

Resource Rule
^^^^^^^^^^^^^

The ``resource`` rule allows you to control which profile(s) are considered when validating a resource.

This rule is useful when you want to:

- Ignore additional profiles declared in ``meta.profile``

Each ``resource`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "resource",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "path", "valueString": "<resource-path>" }
            ]
          },
          { "name": "options", "valueString": "stated" }
        ]
      }
    ]
  }

Fields:

- ``path``: The FHIRPath to the resource being filtered (e.g., ``Bundle.entry[1].resource[0]``)
- ``options``: Must be set to:

  - ``stated`` – Only validate against the base profile of the resource type, ignoring any additional profiles in ``meta.profile``

Coded Rule
^^^^^^^^^^

The ``coded`` rule allows you to enable validation of value set bindings that are normally skipped by default,
such as those with strength ``preferred`` or ``example``.

Each ``coded`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "coded",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "id", "valueString": "<element-id>" }
            ]
          },
          { "name": "options", "valueString": "<option>" },
          { "name": "valueSet", "valueString": "<canonical>" }
        ]
      }
    ]
  }

Fields:

- ``id``: The logical ID or FHIRPath of the coded element to apply the rule to (e.g., ``Patient.communication.language``)
- ``options``: Optional refinement(s) of what to validate:

  - ``concepts`` – Validate only the system/code pair and ignore the ``display`` field
  - ``display`` - Validate both system/code, and warn if display is not correct
- ``valueSet``: Canonical of the ValueSet with an existing binding to the element with logical ID ``id``

Reference Rule
^^^^^^^^^^^^^^

The ``reference`` rule allows you to customize validation behavior for references and canonical elements.
By default, the validator checks both that a reference resolves and that it resolves to one of the allowed types.
This rule lets you relax that behavior to only check resolution, or target specific reference URLs.

Each ``reference`` rule is defined using the following structure inside a FHIR ``Parameters`` resource:

.. code-block:: json

  {
    "name": "rules",
    "part": [
      {
        "name": "reference",
        "part": [
          {
            "name": "filter",
            "part": [
              { "name": "id", "valueString": "<element-id>" },
              { "name": "url", "valueString": "<reference-url>" }
            ]
          },
          { "name": "options", "valueString": "<option>" }
        ]
      }
    ]
  }

Fields:

- ``id``: The logical ID or FHIRPath of the reference element to apply the rule to (e.g., ``Patient.managingOrganization``)
- ``url``: (Optional) Specific reference URL to filter by - if provided, the rule only applies when this specific URL is referenced
- ``options``: Must be one of:

  - ``exists`` – Only validate that the reference resolves to something, skip type checking
  - ``type`` – Validate that the reference resolves to one of the allowed types

Advisor Rules Example: Override, Suppress, and Coded Validation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This example demonstrates how Advisor Rules can be used to customize validation behavior in Firely Server. It shows how to:

- Override the severity of specific issues
- Suppress known or acceptable issues
- Enable validation of weak bindings (e.g., ``preferred`` or ``example``) using the ``coded`` rule

**Before Applying Advisor Rules:**

By default, weak bindings (such as those on ``Observation.category`` or ``Observation.code``) are not validated. Also, issues like extension violations or known warnings are returned at their default severity.

.. code-block:: json

  {
    "resourceType": "OperationOutcome",
    "id": "d35f53fb-24fe-4834-9e27-f3e381940283",
    "meta": {
        "versionId": "7fd10d7a-cc0d-425f-954d-d95589ef349b",
        "lastUpdated": "2025-07-16T13:56:50.666181+00:00"
    },
    "issue": [
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-race"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 14
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "warning",
            "code": "informational",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6006"
                    }
                ],
                "text": "Code '2131-1' from system 'urn:oid:2.16.840.1.113883.6.238' has incorrect display 'Other race', should be 'Other Race' (for slice ombCategory)"
            },
            "expression": [
                "Patient.extension[0].extension[0].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-race).extension[ombCategory].value[x]"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 31
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "warning",
            "code": "informational",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6006"
                    }
                ],
                "text": "Code 'UNK' from system 'http://terminology.hl7.org/CodeSystem/v3-NullFlavor' has incorrect display 'Unknown', should be 'unknown' (for slice ombCategory)"
            },
            "expression": [
                "Patient.extension[0].extension[0].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[ombCategory].value[x]"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 43
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "error",
            "code": "code-invalid",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6007"
                    }
                ],
                "text": "Code '2029-7' from system 'urn:oid:2.16.840.1.113883.6.238' does not exist in the value set 'Detailed ethnicity' (http://hl7.org/fhir/us/core/ValueSet/detailed-ethnicity) (for slice detailed)"
            },
            "expression": [
                "Patient.extension[0].extension[2].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[detailed].value[x]"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 69
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 3
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "ExtensionSchema"
                }
            ],
            "severity": "error",
            "code": "incomplete",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "4000"
                    }
                ],
                "text": "Unable to resolve reference to extension 'http://hl7.org/fhir/us/core/ValueSet/us-core-sexual-orientation'."
            },
            "expression": [
                "Patient.extension, element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 31
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "warning",
            "code": "informational",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6006"
                    }
                ],
                "text": "Code 'UNK' from system 'http://terminology.hl7.org/CodeSystem/v3-NullFlavor' has incorrect display 'Unknown', should be 'unknown' (for slice ombCategory)"
            },
            "expression": [
                "Patient.extension[1].extension[0].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension[ethnicity]->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[ombCategory].value[x]"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 43
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "error",
            "code": "code-invalid",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6007"
                    }
                ],
                "text": "Code '2029-7' from system 'urn:oid:2.16.840.1.113883.6.238' does not exist in the value set 'Detailed ethnicity' (http://hl7.org/fhir/us/core/ValueSet/detailed-ethnicity) (for slice detailed)"
            },
            "expression": [
                "Patient.extension[1].extension[2].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension[ethnicity]->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[detailed].value[x]"
            ]
        }
    ]
  }

**After Applying Advisor Rules:**

The following ``Parameters`` resource defines Advisor Rules to:

- Downgrade ``6007`` issues under ``Patient.extension`` to ``warning``
- Suppress all ``6006`` issues
- Enable code validation for ``Observation.category`` and ``Observation.code``, even if they use ``preferred`` bindings. This rule is only shown here for context to highlight that all rules for all resource types are defined in a single Parameters resource.

.. code-block:: json

    {
      "resourceType": "Parameters",
      "parameter": [
        {
          "name": "override",
          "part": [
            {
              "name": "code",
              "valueString": "6007"
            },
            {
              "name": "severity",
              "valueString": "warning"
            },
            {
              "name": "location",
              "valueString": "Patient.extension*"
            }
          ]
        },
        {
          "name": "suppress",
          "part": [
            {
              "name": "code",
              "valueString": "6006"
            }
          ]
        },
        {
          "name": "rules",
          "part": [ 
            {
              "name": "coded",
              "part": [
                {
                  "name": "filter",
                  "part": [
                    {
                      "name": "id",
                      "valueString": "#Observation.category"
                    }
                  ]
                },
                {
                  "name": "options",
                  "valueString": "concepts"
                }
              ]
            }
          ]
        },
        {
          "name": "rules",
          "part": [ 
            {
              "name": "coded",
              "part": [
                {
                  "name": "filter",
                  "part": [
                    {
                      "name": "id",
                      "valueString": "#Observation.code"
                    }
                  ]
                },
                {
                  "name": "valueSet",
                  "valueString": "http://hl7.org/fhir/us/core/ValueSet/us-core-common-sdoh-assessments"
                },
                {
                  "name": "options",
                  "valueString": "concepts"
                }
              ]
            }
          ]
        }
      ]
    }

**Effect on Validation Output:**

After applying these rules, the resulting ``OperationOutcome`` would look like this:

.. code-block:: json

  {
    "resourceType": "OperationOutcome",
    "id": "d35f53fb-24fe-4834-9e27-f3e381940283",
    "meta": {
        "versionId": "7fd10d7a-cc0d-425f-954d-d95589ef349b",
        "lastUpdated": "2025-07-16T13:56:50.666181+00:00"
    },
    "issue": [
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 43
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "warning",
            "code": "code-invalid",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6007"
                    }
                ],
                "text": "Code '2029-7' from system 'urn:oid:2.16.840.1.113883.6.238' does not exist in the value set 'Detailed ethnicity' (http://hl7.org/fhir/us/core/ValueSet/detailed-ethnicity) (for slice detailed)"
            },
            "expression": [
                "Patient.extension[0].extension[2].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[detailed].value[x]"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 69
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 3
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "ExtensionSchema"
                }
            ],
            "severity": "error",
            "code": "incomplete",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "4000"
                    }
                ],
                "text": "Unable to resolve reference to extension 'http://hl7.org/fhir/us/core/ValueSet/us-core-sexual-orientation'."
            },
            "expression": [
                "Patient.extension, element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension"
            ]
        },
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-authority",
                    "valueUri": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity"
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-line",
                    "valueInteger": 43
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-col",
                    "valueInteger": 21
                },
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/operationoutcome-issue-source",
                    "valueString": "BindingValidator"
                }
            ],
            "severity": "warning",
            "code": "code-invalid",
            "details": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/dotnet-api-operation-outcome",
                        "code": "6007"
                    }
                ],
                "text": "Code '2029-7' from system 'urn:oid:2.16.840.1.113883.6.238' does not exist in the value set 'Detailed ethnicity' (http://hl7.org/fhir/us/core/ValueSet/detailed-ethnicity) (for slice detailed)"
            },
            "expression": [
                "Patient.extension[1].extension[2].valueCoding[0], element Patient(http://hl7.org/fhir/us/core/StructureDefinition/us-core-patient).extension[ethnicity]->Extension(http://hl7.org/fhir/us/core/StructureDefinition/us-core-ethnicity).extension[detailed].value[x]"
            ]
        }
    ]
  }

------

Allow for Specific Profiles
---------------------------

To enable profile-specific validations, set ``Level`` to ``Full``. This ensure validation of the submitted instance against the cardinality constraints as well as any ValueSet-Bindings defined by the profile.
Firely Server will validate against all profiles listed under ``meta.profile`` claim defined in the instance.

Configuring AllowedProfiles
^^^^^^^^^^^^^^^^^^^^^^^^^^^

- When you leave the ``AllowedProfiles`` list empty, Firely Server will permit any resource, provided it passes the general validations set by ``Parsing`` and ``Level``.

- Adding canonical URLs of ``StructureDefinitions`` to the ``AllowedProfiles`` list instructs Firely Server to perform specific checks:

  1. **Profile Existence Check**:
     Firely Server will verify whether the incoming resource declares any of these profiles in its ``meta.profile`` element.

  2. **Conformance Validation**:
     Firely Server will validate the resource against any profiles it claims to conform to in its ``meta.profile`` element. This validation step is governed by the ``Level`` setting, not specifically by ``AllowedProfiles``.


**Example:** If you add the DAF Patient and DAF AllergyIntolerance profiles to ``AllowedProfiles``, Firely Server will only allow resources that declare and conform to these profiles.

Important Notes
^^^^^^^^^^^^^^^

- The resource must explicitly declare conformance to a profile in its ``meta.profile`` for Firely Server to validate against it. Firely Server will **not** try to validate a resource against all the Validation.AllowedProfiles to see whether the resource conforms to any of them, only those that the resource claims conformance to.
- **AuditEvent Logging and AuditEvent Signatures**:
  If enabled, ``AuditEvent`` and ``Provenance`` resources generated by these processes will also be subject to checks against the ``AllowedProfiles``. It is necessary to include the HL7 core canonical URLs of these resources in ``AllowedProfiles`` to ensure they are saved in the database without issues.


::

  {
    "Validation": {
      ...
      "AllowedProfiles": [
        "http://hl7.org/fhir/StructureDefinition/AuditEvent",
        "http://hl7.org/fhir/StructureDefinition/Provenance"
        ...
      ]
    }
  }
