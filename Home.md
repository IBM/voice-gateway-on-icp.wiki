# Short Name

Automating Call Centers with Voice Gateway on IBM Cloud Private

# Short Description

Use the Voice Gateway offering on IBM Cloud Private to automatically orchestrate Twilio's Programmable Voice, Watson Speech to Text, Watson Assistant, and Watson Text to Speech; so that you don't have to!

# Offering Type

Cognitive

# Introduction

This code pattern is a Voice Gateway application that enables companies to automate their call centers using Watson Assistant, Text to Speech, and Speech to Text, without having to orchestrate between all the different services yourself; the Voice Gateway will do that for you.

# Author

By Steve Martinelli & Tanmay Bakshi

# Code

* https://github.com/IBM/voice-gateway-on-icp

# Demo

* N/A

# Video

* N/A

# Overview

When the reader has completed this Code Pattern, they will understand how to:

Provision Watson Assistant, Speech to Text, and Text to Speech services on IBM Cloud
Import a sample Call Center dialog to Watson Assistant
Deploy a Voice Gateway service on IBM Cloud Private
Connect Voice Gateway to Twilio via the SIP communication protocol

## Flow

1. User phones a call center phone number, associated with a Twilio account.
2. The Twilio number connects to a configured Voice Gateway service via the SIP communication protocol. Voice Gateway is running on IBM Cloud Private.
3. Voice Gateway calls Watson Speech to Text to transcribe user input.
4. Based on user input, certain flows in Watson Assistant will be triggered.
5. Any results from Watson Assistant will be transmitted back to the Voice Gateway service via Watson Text to Speech.
6. Voice Gateway will sends the audio back to the Twilio Programmable Voice service.
7. The resulting audio is played back to the user.

![](images/architecture.png)

## Included components

* [IBM Cloud Private](https://www.ibm.com/cloud/private): An on-prem version of IBM Cloud to store your sensitive data and applications.
* [IBM Voice Gateway](https://www.ibm.com/support/knowledgecenter/en/SS4U29/welcome_voicegateway.html): A service that enables you to build apps that leverage Assistant, Text to Speech, and Speech to Text, without having to tie them all in manually.
* [Watson Assistant](https://www.ibm.com/watson/developercloud/conversation.html): Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* [Watson Text to Speech](https://www.ibm.com/watson/developercloud/text-to-speech.html): Converts written text into natural sounding audio in a variety of languages and voices.
* [Watson Speech to Text](https://www.ibm.com/watson/developercloud/speech-to-text.html): A service that converts human voice into written text.
* [Twilio](https://console.ng.bluemix.net/catalog/services/twilio): Integrate voice, messaging, and VoIP into your web and mobile apps.
* [Flask](http://flask.pocoo.org/): is a micro web framework.

## Featured technologies

* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

# Blog

## Blog Title

TBD

## Blog Author

by Steve Martinelli & Tanmay Bakshi

## Blog Content

TBD

# Links

* **Artificial Intelligence Code Patterns**: Enjoyed this Code Pattern? Check out our other [AI Code Patterns](https://developer.ibm.com/code/technologies/artificial-intelligence/).
* **AI and Data Code Pattern Playlist**: Bookmark our [playlist](https://www.youtube.com/playlist?list=PLzUbsvIyrNfknNewObx5N7uGZ5FKH0Fde) with all of our Code Pattern videos
* **With Watson**: Want to take your Watson app to the next level? Looking to utilize Watson Brand assets? [Join the With Watson program](https://www.ibm.com/watson/with-watson/) to leverage exclusive brand, marketing, and tech resources to amplify and accelerate your Watson embedded commercial solution.