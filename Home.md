<!--suppress HtmlDeprecatedAttribute -->
<p align="center">
  <a href="https://github.com/evg4b/uncors" title="uncors">
    <img alt="UNCORS logo" width="60%" src="https://raw.githubusercontent.com/evg4b/uncors/main/.github/logo.png">
  </a>
  <br />
  <span>version: 0.5.0</span>
</p>

## Introduction

Introducing UNCORS, a simple and powerful dev tool for HTTP/HTTPS proxying and CORS header replacement. With its core
features, including HTTPS support, wildcard host mapping, request/response mocking, and comprehensive proxy
functionality, UNCORS improves your development workflow. Stay ahead with upcoming features like static file serving and
response caching.

## List of core features

- CORS header replacement
- [HTTPS support](./2.%20Configuration#https-configuration)
- [Wildcard host mapping](./2.%20Configuration#wilcard-mapping)
- [HTTP/HTTPS proxy support](./2.%20Configuration#proxy-configuration)
- [Response mocking](./3.%20Response%20mocking)
- [Static file serving](./4.%20Static%20file%20serving)
- [Response caching](./5.%20Response%20caching)
- [Request rewriting](./6.%20Request%20rewriting)

## The main idea

The primary goal is to enable developers to send requests from a browser to an API that would typically be inaccessible
due to CORS privacy policy. This functionality proves valuable during application development and testing, eliminating
the need to run the backend locally. A notable feature of this tool is its support for local domains and the ability to
map domains using wildcards.

> [!CAUTION]
> Please be aware that the modification or replacement of CORS headers may introduce potential security vulnerabilities.
> This tool is specifically engineered to optimize the development and testing workflow and is not intended for use in a
> production environment or as a remote proxy server. It has not undergone a thorough security review; therefore, caution
> should be exercised when utilizing it.
