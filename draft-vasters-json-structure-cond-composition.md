---

title: "JSON Structure: Conditional Composition"
category: std

docname: draft-vasters-json-structure-cond-composition-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date: 2026-12-09
consensus: true
v: 3
area: Web and Internet Transport
workgroup: Building Blocks for HTTP APIs
keyword: Internet-Draft
venue:
  group: TBD
  type: Working Group
  mail: TBD
  arch: TBD
  github: "json-structure/conditional-composition"
  latest: "https://json-structure.github.io/conditional-composition/draft-vasters-json-structure-cond-composition.html"

author:
 -
    fullname: Clemens Vasters
    organization: Microsoft Corporation
    email: clemensv@microsoft.com

normative:
  RFC2119:
  RFC8174:
  JSTRUCT-CORE:
    title: "JSON Structure Core"
    author:
      - fullname: Clemens Vasters
    target: https://json-structure.github.io/core/draft-vasters-json-structure-core.html

informative:


--- abstract


This document specifies JSON Structure Conditional Composition, an extension to
JSON Structure Core that introduces composition constructs for combining multiple
schema definitions. In particular, this specification defines the semantics,
syntax, and constraints for the keywords `allOf`, `anyOf`, `oneOf`, and `not`,
as well as the `if`/`then`/`else` conditional construct.


--- middle

# Introduction {#introduction}

This document specifies JSON Structure Conditional Composition, an extension to JSON Structure Core {{JSTRUCT-CORE}} that introduces conditional composition constructs for combining multiple schema definitions. In particular, this specification defines the semantics, syntax, and constraints for the keywords `allOf`, `anyOf`, `oneOf`, and `not`, as well as the `if`/`then`/`else` conditional construct.

# Terminology and Conventions {#terminology-and-conventions}

The key words MUST, MUST NOT, SHALL, SHALL NOT, REQUIRED, SHOULD, and OPTIONAL are to be interpreted as described in {{RFC2119}} and {{RFC8174}}.

Unless otherwise specified, all references to "non-schema" refer to a JSON Structure Core non-schema object, which is an inert JSON object that does not declare a type constraint.

# Composition and Evaluation Model {#composition-and-evaluation-model}

The keywords introduced in this document extend the set of keywords allowed for non-schemas and schemas as defined in JSON Structure Core. In particular, the keywords defined herein MAY extend all non-schema and schema definitions.

The focus of JSON Structure Core is on data definitions. The conditional composition keywords introduced in this document allow authors to define conditional matching rules that use these fundamental data definitions.

A schema document using these keywords is not a data definition; rather, it is a rule set for evaluating JSON node instances against schema definitions and for laying the groundwork for validation.

Fundamentally, evaluating a JSON node against a schema involves matching the node against the schema's constraints.

The outcome of evaluating a JSON node against a schema is ultimately a boolean value that states whether the node met all constraints defined in the schema. The evaluation also creates an understanding of which constraint was met for each subschema during evaluation.

A schema evaluation engine traverses the given JSON node and the schema definition, evaluating the node and the schema recursively. When a conditional composition keyword is encountered, the engine evaluates each subschema independently against the current node and then combines the results as specified by the composition keyword.

The containing schema's effective non-composition constraints form the base
`B`. They remain in force; no operand or branch replaces or weakens them.
For operands `D`, condition `I`, and branches `T` and `E`, evaluation is:

| Construct | Effective constraint |
|---|---|
| `allOf` | `B AND D1 AND ... AND Dn` |
| `anyOf` | `B AND (D1 OR ... OR Dn)` |
| `oneOf` | `B AND exactly-one(D1, ..., Dn)` |
| `not` | `B AND NOT D` |
| `if`/`then`/`else` | `B AND (if I then T else E)` |

An omitted conditional branch imposes no constraint. Concurrent composition
keywords are conjunctive. A redundant constraint does not expand `B`; a
contradiction makes the applicable branch unsatisfiable, not malformed.

In a typed base context, an operand MAY be a constraint fragment that omits
inherited types and shapes. Constraints on inherited properties are combined
recursively. A new property MUST declare a type and be permitted by the base's
additional-property rules. Branch closure includes inherited declared properties;
a branch cannot reopen a closed base. Without such context, an operand MUST
be a Core schema. `if` tests a predicate and `not` excludes its matching subset;
neither is required to be a satisfiable narrowing.

For example, the fragment below narrows an inherited integer without restating
its type:

~~~json
{
  "type": "object",
  "properties": { "score": { "type": "int32" } },
  "required": ["score"],
  "additionalProperties": false,
  "allOf": [{ "properties": { "score": { "minimum": 0 } } }]
}
~~~

# Conditional Composition Keywords {#conditional-composition-keywords}

This section defines several composition keywords that combine schema definitions with evaluation rules. Each keyword has a specific evaluation semantics that determines the outcome of the validation process.

## `allOf` {#allOf}

The value of `allOf` MUST be a non-empty array of schemas or contextual constraint fragments. A JSON node is valid against `allOf` if and only if it satisfies every operand and the containing base.

Consider the following non-schema, which does not define its own type but rather contains an `allOf` keyword with three subschemas:

~~~json
{
  "allOf": [
    {
      "type": "object",
      "properties": {
        "a": { "type": "string" }
      },
      "required": ["a"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "b": { "type": "number" }
      },
      "required": ["b"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "c": { "type": "boolean" }
      },
      "required": ["c"],
      "additionalProperties": true
    }
  ]
}
~~~

Here, a JSON node evaluates to `true` if it is an object with at least three properties `a`, `b`, and `c`, where `a` is a string, `b` is a number, and `c` is a boolean:

~~~json
{
  "a": "string",
  "b": 42,
  "c": true
}
~~~

The JSON node satisfies all constraints defined by all subschemas. Conflicting constraints among subschemas result in an unsatisfiable schema—for example, if two subschemas require the same property to have different types or if one of the subschemas has `additionalProperties` set to `false`.

## `anyOf` {#anyOf}

The value of `anyOf` MUST be a non-empty array of schemas or contextual constraint fragments. A JSON node is valid against `anyOf` if and only if it satisfies at least one operand and the containing base.

Consider the following schema:

~~~json
{
  "anyOf": [
    {
      "type": "object",
      "properties": {
        "a": { "type": "string" }
      },
      "required": ["a"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "b": { "type": "number" }
      },
      "required": ["b"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "c": { "type": "boolean" }
      },
      "required": ["c"],
      "additionalProperties": true
    }
  ]
}
~~~

Here, a JSON node evaluates to `true` if it is an object with at least one of the properties `a`, `b`, or `c`, where `a` is a string, `b` is a number, and `c` is a boolean:

~~~json
{
  "a": "string"
}
~~~

or

~~~json
{
  "b": 42,
  "c": true
}
~~~

Both JSON nodes satisfy the constraints defined by at least one subschema.

## `oneOf` {#oneOf}

The value of `oneOf` MUST be a non-empty array of schemas or contextual constraint fragments. A JSON node is valid against `oneOf` if and only if it satisfies exactly one operand and the containing base.

Consider the following schema:

~~~json
{
  "oneOf": [
    {
      "type": "object",
      "properties": {
        "a": { "type": "string" }
      },
      "required": ["a"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "b": { "type": "number" }
      },
      "required": ["b"],
      "additionalProperties": true
    },
    {
      "type": "object",
      "properties": {
        "c": { "type": "boolean" }
      },
      "required": ["c"],
      "additionalProperties": true
    }
  ]
}
~~~

Here, a JSON node evaluates to `true` if it is an object with exactly one of the properties `a`, `b`, or `c`, where `a` is a string, `b` is a number, and `c` is a boolean:

~~~json
{
  "a": "string"
}
~~~

The following JSON node evaluates to `false` because it matches two subschemas:

~~~json
{
  "a": "string",
  "b": 42
}
~~~

## `not` {#not}

The value of `not` MUST be one schema or contextual constraint fragment. A JSON node is valid if it satisfies the containing base and does not satisfy that operand. For example:

~~~json
{
  "not": { "type": "string" }
}
~~~

Here, a JSON node evaluates to `true` if it is not a string:

~~~json
42
~~~

## `if`/`then`/`else` {#if-then-else}

The values of the keywords `if`, `then`, and `else` are schema objects. If the processed JSON node is valid against the `if` schema, the `then` schema further constrains the JSON node and MUST match the input. If the processed JSON node is not valid against the `if` schema, the `else` schema further constrains the JSON node and MUST match the input.

Consider the following schema:

~~~json
{
  "if": {
    "type": "object",
    "properties": {
      "a": { "type": "string" }
    },
    "required": ["a"]
  },
  "then": {
    "type": "object",
    "properties": {
      "b": { "type": "number" }
    },
    "required": ["b"]
  },
  "else": {
    "type": "object",
    "properties": {
      "c": { "type": "boolean" }
    },
    "required": ["c"]
  }
}
~~~

As with every other schema object introduced by this document (`allOf`,
`anyOf`, `oneOf`, `not`), each of `if`, `then`, and `else` is itself a schema
object under JSON Structure Core {{JSTRUCT-CORE}}. In a standalone context it
MUST carry a `type` keyword; `properties` alone does not establish an object
type. In a typed enclosing context, a fragment MAY omit a type supplied by
that context.

Here, a JSON node evaluates to `true` if it is an object with a property `a` that is a string; then it must also have a property `b` that is a number:

~~~json
{
  "a": "string",
  "b": 42
}
~~~

Otherwise, if the JSON node does not have a property `a` that is a string, it must have a property `c` that is a boolean:

~~~json
{
  "c": true
}
~~~

or

~~~json
{
  "a": 42,
  "c": false
}
~~~

## Enabling the Extensions {#enabling-the-extensions}

The conditional composition extensions can be enabled in a schema or meta-schema
by adding the `JSONStructureConditionalComposition` key to the `$uses` clause when
referencing the extended meta-schema:

~~~ json
{
  "$schema": "https://json-structure.org/meta/extended/v0/#",
  "$id": "https://example.com/scalar-choice",
  "name": "ScalarChoice",
  "$root": "#/definitions/ScalarChoice",
  "$uses": [
    "JSONStructureConditionalComposition"
  ],
  "definitions": {
    "ScalarChoice": {
      "type": ["string", "number"],
      "oneOf": [
        { "type": "string" },
        { "type": "number" }
      ]
    }
  }
}
~~~

Conditional composition is enabled by default in the validation meta-schema:

~~~ json
{
  "$schema": "https://json-structure.org/meta/validation/v0/#",
  "$id": "https://example.com/scalar-choice",
  "name": "ScalarChoice",
  "$root": "#/definitions/ScalarChoice",
  "definitions": {
    "ScalarChoice": {
      "type": ["string", "number"],
      "oneOf": [
        { "type": "string" },
        { "type": "number" }
      ]
    }
  }
}
~~~


# Security Considerations {#security-considerations}

- The use of composition keywords does not alter the security model of JSON Structure Core; however, excessive nesting or overly complex compositions may impact performance and resource usage.
- Implementations MUST ensure that all subschema references resolve within the same document or trusted sources to prevent external schema injection.

# IANA Considerations {#iana-considerations}

This document does not require any IANA actions.

--- back

# Changes from draft-vasters-json-structure-cond-composition-03
{:numbered="false"}

- Defined composition as constraining, not replacing, the containing schema.
- Allowed typed contexts to supply operand types and shapes; clarified
  standalone typing, inherited properties, and closed objects.
- Corrected the activation identifier and made the scalar-choice examples
  designate their root union via `$root`.

# Changes from draft-vasters-json-structure-cond-composition-01
{:numbered="false"}

- Aligned introduction terminology with document title ("Conditional
  Composition" instead of "Conditionals").
- Improved awkward sentence structure in the introduction.
- Removed unused/obsolete RFC 4646 from normative references.

# Changes from draft-vasters-json-structure-cond-composition-00
{:numbered="false"}

- No changes; date update only.

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
