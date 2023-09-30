# Password Generator Legacy Library

Password Generator Legacy Library is a library that simply generates a password.

## Method Arguments

### `generatePassword()` Method Arguments

- `Text component` - Specifies the text component for the output (Required)

### `copyPassword()` Method Arguments

- `Text component` - Specifies the text component for the output (Required)

## Method Tree

- `Generator`

    - `generatePassword()` - Generates a password

    - `copyPassword()` - Copies the generated password to the clipboard

- `Options`
  
    - `INCLUDE_NUMBERS` - Whether to include numbers in the generated password

    - `INCLUDE_SYMBOLS` - Whether to include symbols in the generated password

    - `INCLUDE_LOWERCASE` - Whether to include lowercase letters in the generated password

    - `INCLUDE_UPPERCASE` - Whether to include UPPERCASE letters in the generated password
    
    - `PASSWORD_LENGTH` - The specified length of the generated password
  
    - `LOWERCASE` - The lowercase alphabet
    
    - `UPPERCASE` - The UPPERCASE alphabet
    
    - `SYMBOLS` - All known symbols

# How to build Password Generator Legacy

This guide will show you how to build Password Generator Legacy. The guide is mainly optimized for Windows PCs.

## Prerequisites

The prerequisites you will need to build the legacy version of Password Generator are as follows:

- a JDK versioned **17** - I recommend getting [Eclipse Adoptium's OpenJDK](https://adoptium.net/temurin/releases/?os=windows&package=jdk&version=17)

- A Java IDE of your choice - I recommend getting the [Eclipse IDE](https://www.eclipse.org/downloads/packages/installer) as that's the IDE it was developed on

- Git

## Cloning the repository

To clone Password Generator in Git, run the following command:

```
git clone https://github.com/Hedreon/PasswordGeneratorLegacy
```

Wait for the command to finish cloning.

## Building

Before you build, you have to first open the project in Eclipse IDE, locate the root folder of the repository, and wait for it to finish setting up completely.

To build the project, go down to the "Gradle Tasks" tab and expand the "PasswordGeneratorLegacy" tree. Once the tree has expanded, expand the "build" tree and double click on "build" (same name) to build the project.