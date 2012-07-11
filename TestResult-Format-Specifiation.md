# TestResult Format Specification Version 1
## Editor's Draft 11 July 2012
<dl>
  <dt>This version</dt>
  <dd>https://github.com/jquery/testswarm/wiki/TestResult-Report-Specification</dd>
  <dt>Editors</dt>
  <dd><a href="https://github.com/Krinkle">Timo Tijhof</a></dd>
</dl>

***
## 1. Introduction

This document describes how the test results of a test suite should be represented. It is intended to be portable and flexible for usage in environments that use one or more test frameworks.

This report can be transported between applications in various different formats (as long as they support nested key/value pairs, where a key can be any string, and a value a number, boolean, string, array or object). The recommended format, however, is JSON (see also [www.json.org](http://www.json.org/) / [RFC 4627](https://www.ietf.org/rfc/rfc4627.txt)). This document will use the JSON format in examples.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

## 2. Structures
The structure of a TestResult Report (hereafter referred to as "report") must have exactly one top-most group of key/value pairs (hereafter referred to as "objects" having "properties") that follows the specification for the "Root" structure, as specified in section 2.1 below.

All of these objects specified below have one common requirement. They must have all of the described properties. Additional properties not specified below are not permitted. And, with the exception of those marked as "optional", none of the properties specified below may be permitted.

### 2.1 Root
Both the `groups` and `assertions` properties are optional. This allows for usage for simple linear test suites, as as well test suites that have a deeply nested hierarchy. Both may be present simultaneously, which indicates that some assertions are not contained in a group. Though both are optional, the root must contain at least one of `groups` or `assertions`.

#### 2.1.1 <code id="root.name">name</code>
* Required
* Content: String

Free form text. Title of the test suite for display purposes. Must not be used for unique identification. May contain some kind of identification for human readers to identify a certain version of build, but does not have to.


#### 2.1.2 <code id="root.summary">summary</code>
* Required
* Content: Summary Object

#### 2.1.3 <code id="root.time">time</code>
* Optional
* Content: Number

The total run-time of all assertions in this test suite. This sum should match the recursively calculated sum of all assertion times. However it does not have to match that sum. The root time may include execution time between assertions (like a setup or teardown for a group or the test suite as a whole) if a user chooses to do so. 

#### 2.1.4 <code id="root.groups">groups</code>
* Optional
* Content: Array containing Group objects


#### 2.1.5 <code id="root.assertions">assertions</code>
* Optional
* Content: Array containing Assertion objects

### 2.2 Summary
The values of a summary object should reflect the sum of all containing groups and/or assertions (recursively).

### 2.3 Group
### 2.4 Assertion
### 2.5 Source
### 2.6 Result