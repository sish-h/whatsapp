# Whatsapp
A JavaScript library for interacting with the Whatsapp web API.

## What it does
This library provides a simple interface for sending and receiving messages on Whatsapp using the web API. It handles authentication, message formatting, and more.

## Installation
To get started, run the following command in your terminal:
```bash
npm install
```
This will install all the required dependencies.

## Running the example
Create a new file called `example.js` and require the library:
```javascript
const Whatsapp = require('./whatsapp');
const whatsapp = new Whatsapp();

whatsapp.send('Hello, world!')
  .then(() => console.log('Message sent'))
  .catch(error => console.error(error));
```
Run the example using Node:
```bash
node example.js
```
This will send a message with the text "Hello, world!" to the default recipient.

## Notes
Make sure to replace the default recipient with your own phone number or contact. Also, keep in mind that this library is for personal use only and may not work for production environments due to Whatsapp's API limitations.