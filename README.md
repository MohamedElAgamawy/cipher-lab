# Cipher lab

Encode and decode messages with six ciphers, from Caesar to DES.

**[Try it](https://mohamedelagamawy.github.io/demos/ciphers/)**

[![Cipher lab](https://mohamedelagamawy.github.io/img/ciphers.webp)](https://mohamedelagamawy.github.io/demos/ciphers/)

## What it does

- **Six ciphers**: Caesar, Vigenère, Autokey, Rail fence, Hill and DES
- **Break a Caesar message** without knowing its key
- **Checked against published answers** in the tests

Built with React, TypeScript and Vite.

## Run it on your computer

You need Node.js 24 or newer.

```
npm install
npm run dev
```

`npm test` checks the rules, and `npm run build` makes the files for a web server.

## How it works

`src/ciphers.ts` holds the five classic ciphers and `src/des.ts` holds DES, each as plain functions. These ciphers are for learning. Don’t use them to protect real secrets.

## Where it comes from

The first version was a C# program. This is a new version for the web, and none of the old code is here.

I made this version in 2026 with AI assistance. It isn’t client work.
