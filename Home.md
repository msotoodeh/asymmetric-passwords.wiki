# Welcome to the asymmetric-passwords wiki!

## **Overview**

Asymmetric Passwords is a project designed to "make passwords private". Traditional authentication mechanisms typically require transmitting or storing plaintext passwords or standard hashes on remote servers, exposing systems to credential-stuffing attacks and database breaches if leaked.

This library implements cryptographic mechanisms allowing password verification to leverage asymmetric principles—decoupling the secret known by the user from the verification data stored by the server.
Core Features & Multi-Language Support

    **Client-Side Privacy**: The server never learns the user's raw password or a standard traditional hash that can be cracked offline if leaked.

    **Asymmetric Verification**: Utilizing public/private key cryptography paradigms applied to password authentication, ensuring that possession of the verifier on the server-side does not allow an attacker (or compromised server) to impersonate the user or recover the password.

    **Supported Languages**:

        **C++**: Portable, high-performance C++ implementation suitable for backend servers, embedded systems, or native client applications.

        **JavaScript**: Native client-side Web/JavaScript implementation allowing direct integration into browser-based web applications and web pages.
