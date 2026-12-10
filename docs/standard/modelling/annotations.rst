.. _using-annotations:

Using annotations
=================

.. highlights::

    **Key requirements:** Where a value was changed to fit BODS, the field SHOULD hold the value after the change and a 'transformation' annotation SHOULD give the original value in ``description``. ``transformedContent`` is for an additional representation of the value in the field, such as a translation.

    While a reported discrepancy is open, the disputed field SHOULD carry a 'commenting' or 'linking' annotation. A correction SHOULD be published as a new statement with a 'correcting' annotation that gives the original value in ``description``.

Overview
--------

Every statement can carry an ``annotations`` array. Each :ref:`Annotation <schema-annotation>` points at the part of the statement it describes, using a JSON Pointer in ``statementPointerTarget``, and says why it was made, using a code from the Annotation Motivation codelist. See :ref:`schema-codelists` for the list of codes.

This page covers two common uses:

* recording that a value was changed on its way into BODS (a *transformation*)
* recording that a value has been reported as wrong, and what happened next (a *discrepancy report*)

Annotations describe statements. They do not change what a statement means: a data user who ignores every annotation still reads the statement correctly, but with less context. Since statements are immutable, adding, changing or removing an annotation means publishing a new statement, as described in :ref:`information-updates` (see Full requirements).

Recording a transformation
--------------------------

Publishers often change values so that they fit BODS. Examples include:

* a date written in words in the source ("1 November 2018") published as ``2018-11-01``
* a role named in the source's own vocabulary mapped to a code from the Interest Type codelist
* a name published in one script and transliterated into another

There are two cases, and they use the annotation fields differently.

The value was changed to fit BODS
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Where a value from the source was changed to fit the schema or a codelist, and the change loses information or is not obvious:

* the field SHOULD hold the value after the change, since this is the value that conforms to the schema and the value data users will read
* an annotation with ``motivation`` 'transformation' SHOULD point at the field
* its ``description`` SHOULD say what was changed and give the value as it appeared in the source
* ``transformedContent`` SHOULD NOT be used. It would only repeat the value in the field.

A field with a format, such as a date, cannot hold a value in any other form. So the original value cannot go in the field and its normalised form in ``transformedContent``.

For example, a register records the start of an interest as "1 November 2018 (approximately)":

.. code-block:: json
   
   {
     "statementPointerTarget": "/recordDetails/interests/0/startDate",
     "motivation": "transformation",
     "description": "The register gives this date as '1 November 2018 (approximately)'. Converted to an ISO 8601 date by the publisher.",
     "creationDate": "2026-12-10",
     "createdBy": {
       "name": "Example Publisher"
     }
   }

Where the source's own word for a value has a place in the schema, use that place instead of an annotation. For example, the source's name for an interest goes in ``interest.details``, and its name for a type of entity in ``entityType.details``. Annotate only when the change loses information or would surprise a data user. An annotation on every field makes the important ones harder to find.

An additional representation of the value
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Where the field holds the value as published, and the publisher also provides it in another form, such as a translation, a transliteration or another date format:

* the field holds the value as published
* an annotation with ``motivation`` 'transformation' points at the field
* ``description`` names the transformation (e.g. 'translation')
* ``transformedContent`` holds the value in its other form

This is the approach described in :ref:`Representing alternative languages <languages>` for fields that have no place of their own for a translation.

.. code-block:: json
   
   {
     "statementPointerTarget": "/recordDetails/addresses/0/address",
     "motivation": "transformation",
     "description": "translation (from Greek into English)",
     "transformedContent": "1 Example Street, Athens"
   }

Recording a discrepancy report
------------------------------

Many beneficial ownership regimes let or require obliged entities, competent authorities or the public to report that a register's record is wrong. The register then investigates, and either corrects the record or confirms it. Some registers show that a record is under investigation while this happens.

BODS has no fields for a discrepancy report. The pattern below uses annotations so that a data user can see that a value is disputed, and can follow its correction.

While a report is open
^^^^^^^^^^^^^^^^^^^^^^

When a register records a discrepancy report and makes that fact public, it SHOULD publish a new statement for the record concerned, with:

* the same ``recordId``, ``recordStatus`` 'updated' and a new ``publicationDetails.publicationDate``
* the disputed values unchanged
* an annotation pointing at the disputed field or object, with ``motivation`` 'commenting' and a ``description`` saying that a discrepancy has been reported, when, and what about

Where the register publishes a notice about the report, the annotation MAY instead use ``motivation`` 'linking', with the notice's address in ``url``.

The ``description`` SHOULD NOT name the person who made the report, or repeat personal data that the register does not otherwise publish.

.. code-block:: json
   
   {
     "statementPointerTarget": "/recordDetails/interests/0/share",
     "motivation": "commenting",
     "description": "Discrepancy reported to the register on 2026-11-03: the share held is reported to differ from the register's record. Under investigation.",
     "creationDate": "2026-11-05",
     "createdBy": {
       "name": "Example Register",
       "uri": "https://register.example.org"
     }
   }

When the report is resolved
^^^^^^^^^^^^^^^^^^^^^^^^^^^

If the record is corrected, the register SHOULD publish a new statement for the record, with:

* the corrected value
* an annotation pointing at the corrected field, with ``motivation`` 'correcting' and a ``description`` that gives the original value and says that the correction followed a discrepancy report
* no 'commenting' annotation about the open report

.. code-block:: json
   
   {
     "statementPointerTarget": "/recordDetails/interests/0/share",
     "motivation": "correcting",
     "description": "Corrected following a discrepancy report of 2026-11-03. The share was previously recorded as exactly 30%.",
     "creationDate": "2026-12-01",
     "createdBy": {
       "name": "Example Register",
       "uri": "https://register.example.org"
     }
   }

The original value goes in ``description``, not ``transformedContent``, which may only be used with ``motivation`` 'transformation'. See also the error correction section of :ref:`information-updates` and the error correction example in :ref:`guidance-dates` for which dates change.

If the record is confirmed as correct, the register SHOULD publish a new statement without the 'commenting' annotation. It MAY add a 'commenting' annotation saying that a discrepancy report was examined and the record confirmed.

When two sources disagree
^^^^^^^^^^^^^^^^^^^^^^^^^

A publisher that combines data from several sources may find that they disagree, for example on whether a company is still active. Where the publisher keeps both sources' statements, it SHOULD NOT change either value and SHOULD NOT use 'correcting', which means the value was changed. It MAY add an annotation with ``motivation`` 'commenting' to each statement, naming the other source and the value it gives.

.. code-block:: json
   
   {
     "statementPointerTarget": "/recordDetails/dissolutionDate",
     "motivation": "commenting",
     "description": "Example Business Register records this company as dissolved on 2019-04-03. GLEIF records the entity as ACTIVE.",
     "creationDate": "2026-12-10",
     "createdBy": {
       "name": "Example Republisher"
     }
   }

What annotations cannot record
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Some registers record more about a discrepancy report than this pattern can carry in structured form: its status, a reason code from a fixed list, or whether the register itself or a third party raised it. In BODS these can only go in ``description`` as text. Work on representing register statuses is in `issue 389 <https://github.com/openownership/data-standard/issues/389>`_, and on the Annotation Motivation codelist in `issue 638 <https://github.com/openownership/data-standard/issues/638>`_.
