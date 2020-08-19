## Abstract

The paper talks about PKI (public key infrastructure) based password less authentication protocol which uses LDS (Linked Data Signature) and JWT (JSON Web Token) to securely authenticate and authorize users into applications without using legacy credentials (username and password) and protect user data at the same time. The protocol aims to accomplish two goals; a) How a PKI based passwordless authentication solution can be implemented and adopted easily and can become a better alternative for password based solutions? b) How PKI based solutions can protect user data by not letting the server store any sensitive user personal information but still letting the user use the application the way they were using it earlier? 
The paper further evaluates the basic auth and pki auth on the following metrics: trust, data protection, usability, security; 

Keywords: _PublickeyInfracture, PKI, Cryptography, Authentication, Authorization_

## Introduction

## Problem Statement

## Proposed Solution

## Implementation

### Basic concepts

Before we jump into the protocol, let us brush up our knowledge on some of the core concepts which we are going to use in our protocol.  

#### JSON-ld

JSON-LD is an abbreviation for _JavaScript Object Notation for Linked Data_. In order to understand JSON-LD, we must understand __Linked Data__ first. Normally, when a communication happens over web between send and receiver, they passes unstructured data to each other. The unstructured data are inefficient and inaccurate as the recipient system might not be able to understand what this data is about. Moreover, it also can not know what to do with this data or how to relate this data to other data. The problem is more evident when the communicating bodies are two machines/systems. This where _Linked Data_ comes into picture which not only provides schema, which help them understand what is this data, to the data but also adds context and embed links to other pieces of data.  It is a way to create a network of standards-based, machine-readable data across Web sites which allows an application to start at one piece of linked data, and follow embedded links to other pieces of linked data that are hosted on different sites across the Web [1]. The Linked Data is recommended best practice for exposing, sharing and connecting information on the Web using standards, such as URLs, to identity things and their properties. 

JSON-LD is a syntax to serialize Linked Data in JSON format.  It is based on the already successful JSON format and provides a way to help JSON data interoperate at Web-scale [2]. It is designed to be usable directly as JSON, with no knowledge of RDF [3].

#### Linked Data Signatures

With increase in usage of Linked Data for a variety of applications, there is certainly  a need to be able to verify the authenticity and integrity of these documents, which can be guaranteed by appending a mathematical _proof_ whose values is a digital signature of the document. Basically, it adds authentication and integrity protection to linked data documents through the use of mathematical proofs without sacrificing Linked Data features such as extensibility and composability [4]. 

Example:

Take a look at a simple linked data document:

```json
{
  "@context": "https://w3id.org/identity/v1",
  "title": "Hello World!"
}
```

Now to add authenticity, we can further add _proof_ property with the above document. 

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://www.w3.org/2018/credentials/examples/v1"
  ],
  "title": "Hello World!",
  "proof": {
    "type": "Ed25519Signature2018",
    "proofPurpose": "assertionMethod",
    "created": "2017-09-23T20:21:34Z",
    "verificationMethod": "did:example:123456#key1",
    "challenge": "2bbgh3dgjg2302d-d2b3gi423d42",
    "domain": "example.org",
    "jws": "eyJ0eXAiOiJK...gFWFOEjXk"
  }
}
```
As you can see the example lds-proof document uses `Ed25519Signature2018` proof type to produce verifiable digital signature. 


#### JWT

### Registration

#### UserDoc.json

#### Credential.json

### Authentication

### Authorization

### Recover Profile

## Evaluation Metrics

## Security Concerns 

## Disclaimers



## Conclusion

## Reference

1. W3C Linked Data https://www.w3.org/TR/json-ld11/#introduction
2. JSON for Linking Data https://json-ld.org/
3. W3C RDF https://www.w3.org/TR/rdf11-concepts/
4. W3C ld-proofs https://w3c-ccg.github.io/ld-proofs/