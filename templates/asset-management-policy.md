---
title: Asset Management Policy
satisfies:
  SOC 2:
    - CC6.1
    - CC6.3
    - CC6.5
tags:
    - security
variables:
  - key: exception_approver
    question: "Who approves exceptions to this policy?"
    hint: "approver of requests for an exception to this policy, e.g., IT Manager"
    type: text
    default: "IT Manager"
  - key: violation_contact
    question: "Who receives reports of violations of this policy?"
    hint: "recipient of reports of violations of this policy, e.g., IT Manager"
    type: text
    default: "IT Manager"
---

## Purpose

To identify organizational assets and define appropriate protection responsibilities. To ensure that information receives an appropriate level of protection in accordance with its importance to the organization. To prevent unauthorized disclosure, modification, removal, or destruction of information stored on media.

## Scope

This policy applies to all {{company_name}} owned or managed information systems.

## Policy

### Inventory of Assets

Assets associated with information and information processing facilities that store, process, or transmit classified information shall be identified and an inventory of these assets shall be created and maintained.

### Ownership of Assets

Assets maintained in the inventory shall be owned by a specific individual or group within {{company_name}}.

### Acceptable Use of Assets

Rules for the acceptable use of information, assets, and information processing facilities shall be identified and documented in the *Information Security Policy <sup>2</sup>*.

### Loss or Theft of Assets

All {{company_name}} personnel must immediately report the loss of any information systems, including portable or laptop computers, smartphones, PDAs, authentication tokens (keyfobs, one-time-password generators, or personally owned smartphones or devices with a {{company_name}} software authentication token installed) or other devices that can store and process or help grant access to {{company_name}} data.

### Return of Assets

All employees and third-party users of {{company_name}} equipment shall return all of the organizational assets within their possession upon termination of their employment, contract, or agreement.

### Handling of Assets

Employees and users who are issued or handle {{company_name}} equipment are expected to use reasonable judgment and exercise due care in protecting and maintaining the equipment.

Employees are responsible for ensuring that company equipment is secured and properly attended to whenever it is transported or stored outside of company facilities.

All mobile devices shall be handled in accordance with the Information Security Policy <sup>3</sup>.

Excepting employee-issued devices, no company computer equipment or devices  may be moved or taken off-site without appropriate authorization from management.

### Asset Disposal & Re-Use

Company devices and media that stored or processed confidential data shall be securely disposed of when no longer needed. Data must be erased prior to disposal or re-use, using an approved technology in order to ensure that data is not recoverable. Or a Certificate of Destruction (COD) must be obtained for devices destroyed by a third-party service.

Please refer to [NIST Special Publication 800-88 Revision 1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf) “Guidelines for Media Sanitization” in order to select which methods are appropriate.

### Customer Asset Return <sup>4</sup>

Any physical assets owned by customers shall be promptly returned to the customer following service termination in accordance with the terms of contract or service agreement.

## Exceptions

Requests for an exception to this policy must be submitted to the {{exception_approver}} for approval.

## Violations & Enforcement

Any known violations of this policy should be reported to the {{violation_contact}}. Violations of this policy can result in immediate withdrawal or suspension of system and network privileges and/or disciplinary action in accordance with company procedures up to and including termination of employment.

<hr />

<sup>1</sup> All fields in this document marked by angled brackets &lt; &gt;  and highlighted must be filled in.

<sup>2</sup> This is a reference to another Openlane policy. If you are not planning on using this policy, remove this reference. You can describe your company’s rules for the acceptable use of information, assets, and information processing facilities here. Alternately, if applicable, other references you might be able to use are your company’s Acceptable Use Policy or your company’s Employee Handbook

<sup>3</sup> This is a reference to another Openlane policy. If you are not planning on using this policy, remove this reference and describe your company’s rules for the acceptable use of information, assets, and information processing facilities. Alternatively, if your company has a Mobile Device Policy, you can reference that here.

<sup>4</sup> Added customer asset return policy for ISO 27017. Delete if not relevant.
