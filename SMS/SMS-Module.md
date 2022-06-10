# SMS Module

## Table of contents

* [[Send SMS|SMS-Sending-SMS]]
* [[SMS settings|SMS-Settings]]
* [[SMS logs|SMS-Logs]]
* [[SMS events|SMS-Events]]

## Initial statement

The "SMS" Module was created to enable and track SMS sending for  OpenMRS users.

It can be used to send SMS with configured content, time of sending and custom parameters to chosen recipients.

It enables to track all SMS messages sent including but not limited to their: 

* ID, 
* Phone Number, 
* Message Content, 
* SMS Direction, 
* Provider ID,
* Delivery Status, 
* Error Message, 
* Modification Date, 
* Modified By, 
* OpenMRS ID. 

## Description

The SMS API module provides implementers with an event-driven SMS framework. Implementers can test this module on its own to send SMS messages via the user interface. This module can also be combined with other modules to create event-basedSMS messaging campaigns. This module connects with external SMS providers, like Nexmo. Providers are configured in the [[SMS Settings|SMS-Settings]].

## Access rights

The SMS module protects access to its functionality using an SMS module Privilege Role In OpenMRS Connect For Life System only the user with Admin privileges has this Role and can access SMS functionalities by choosing SMS functionality from System Administration.

[[/uploads/sms1.1.png]]

[[/uploads/sms1.2.png]]
