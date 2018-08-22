# Short Name

Create a next generation call center with Voice Gateway

# Short Description

Use the Voice Gateway offering on IBM Cloud Private to orchestrate Watson and Twilio

# Offering Type

Cognitive

# Introduction

This code pattern is a Voice Gateway walkthrough that enables companies to automate their call centers using Watson Assistant, Text to Speech, and Speech to Text, without having to orchestrate between all the different services yourself; the Voice Gateway will do that for you.

# Author

By Steve Martinelli & Tanmay Bakshi

# Code

* https://github.com/IBM/voice-gateway-on-icp

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=AG3rti3yV1E

# Overview

IBM Voice Gateway enables direct voice interactions over a telephone with a cognitive self-service agent or the ability to transcribe a phone call between a caller and agent so that the conversation can be processed with analytics for real-time agent feedback. Voice Gateway orchestrates Watson services and integrates them with a public or private telephone network by using the Session Initiation Protocol (SIP).

IBM Voice Gateway allows deployers to:

* Improve telephone-based customer service: Connect IBM Watson services to your telephone systems, allowing it to answer queries from callers, do call triage and transfer to appropriate agents if necessary.
* Drive down costs: Reduce costs by using IBM Watson to handle some of your calls instead of call center agents.
* Deployment flexibility: Connect seamlessly to the IBM Watson services in IBM Cloud from either a cloud-based or on-premises IBM Voice Gateway deployment.

When the reader has completed this Code Pattern, they will understand how to:

* Provision Watson Assistant, Speech to Text, and Text to Speech services on IBM Cloud
* Import a sample Call Center dialog to Watson Assistant
* Deploy a Voice Gateway service on IBM Cloud Private
* Connect Voice Gateway to Twilio via the SIP communication protocol

## Flow

1. User phones a call center phone number, associated with a Twilio account.
2. The Twilio number connects to a configured Voice Gateway service via the SIP communication protocol. Voice Gateway is running on IBM Cloud Private.
3. Voice Gateway calls Watson Speech to Text to transcribe user input.
4. Based on user input, certain flows in Watson Assistant will be triggered.
5. Any results from Watson Assistant will be transmitted back to the Voice Gateway service via Watson Text to Speech.
6. Voice Gateway will sends the audio back via the Elastic SIP Trunk.
7. The resulting audio is played back to the user.

![](https://github.com/IBM/voice-gateway-on-icp/blob/master/images/architecture.png)

## Included components

* [IBM Cloud Private](https://www.ibm.com/cloud/private): An on-prem version of IBM Cloud to store your sensitive data and applications.
* [IBM Voice Gateway](https://www.ibm.com/support/knowledgecenter/en/SS4U29/welcome_voicegateway.html): A service that enables you to build apps that leverage Assistant, Text to Speech, and Speech to Text, without having to tie them all in manually.
* [Watson Assistant](https://www.ibm.com/watson/developercloud/conversation.html): Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* [Watson Text to Speech](https://www.ibm.com/watson/developercloud/text-to-speech.html): Converts written text into natural sounding audio in a variety of languages and voices.
* [Watson Speech to Text](https://www.ibm.com/watson/developercloud/speech-to-text.html): A service that converts human voice into written text.
* [Twilio](https://console.ng.bluemix.net/catalog/services/twilio): Integrate voice, messaging, and VoIP into your web and mobile apps.

## Featured technologies

* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.

# Blog

## Blog Title

Our first IBM Voice Gateway code pattern demonstrates how to use AI and Hybrid Cloud to create a next generation call center

## Blog Author

by Steve Martinelli & Tanmay Bakshi

## Blog Content

https://github.ibm.com/stevemar/shareables/tree/master/voice-gateway-blog

# Links

* [Deploy IBM Cloud Private](https://github.com/IBM/deploy-ibm-cloud-private/): Instructions and scripts to automate the deployment of IBM Cloud Private on several platforms.
* [Getting started with Voice Gateway](https://www.ibm.com/support/knowledgecenter/en/SS4U29/gettingstarted.html): Instructions on how to get started with Voice Gateway on Docker, Kubernetes, and IBM Cloud Private.
* [Setting up a Twilio SIP trunks](https://www.ibm.com/support/knowledgecenter/SS4U29/twilio.html): Setting up a Twilio SIP trunk for self-service agents with IBM Voice Gateway.
