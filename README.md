# Bank Account

## Overview

Bank Account is a Java application built with Maven. The project's entry point is the `bankaccount.BankAccount` class, as configured in `pom.xml`.

## Tech Stack

- **Java** (release 26, as configured in `pom.xml`)
- **Maven** for building and running the project

## Prerequisites

- A JDK compatible with the Java release configured in `pom.xml`
- Apache Maven

## Build

Compile the project with:

```bash
mvn compile
```

## Run

Run the application through Maven with:

```bash
mvn exec:java
```

This uses the main class configured in `pom.xml` (`bankaccount.BankAccount`).

## Project Structure

```text
Bank-Account/
├── pom.xml   # Maven project configuration
└── src/      # Application source code
```
