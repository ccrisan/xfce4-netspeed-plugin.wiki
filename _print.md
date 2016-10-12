# Contents

* [Abstract](#markdown-header-abstract)
* [Terminology & Architecture](#markdown-header-terminology-architecture)
    * [Devices](#markdown-header-devices)
    * [Gateways](#markdown-header-gateways)
    * [Device Messages & Records](#markdown-header-device-messages-records)
    * [Device Settings](#markdown-header-device-settings)
    * [Chat](#markdown-header-chat)
    * [Firmware & Features](#markdown-header-firmware-features)
        * [Device Features](#markdown-header-device-features)
        * [Examples](#markdown-header-device-features)
* [Recommendations](#markdown-header-recommendations)
* [Constraints](#markdown-header-constraints)
* [Tracking Data Records](#markdown-header-tracking-data-records)
    * [Tracking Fields](#markdown-header-tracking-fields)
    * [Events](#markdown-header-events)
* [API Calls](#markdown-header-api-calls)
    * [Parameters](#markdown-header-parameters)
    * [Protocol & Data Format](#markdown-header-protocol-data-format)
    * [Authentication](#markdown-header-authentication)
    * [Gateway Server](#markdown-header-gateway-server)
    * [Gateway Client](#markdown-header-gateway-client)


# Abstract

This document describes the interface between an external device gateway and the SafeFleet Platform. Its purpose is to help integrating telematics devices with the SafeFleet system.


# Terminology & Architecture

## Devices

In the context of this document, a telematics *device* is a piece of hardware mounted on a vehicle, capable of capturing and sending tracking data, such as the position or the speed of the vehicle.

Devices are identified by their IMEI, a unique numeric string of at most 16 characters. In addition to the IMEI, the following details are important for each device:

 * *ICCID* is the unique identifier of the SIM card inserted into the device; this field is usually reported by the device at reset or on demand
 * *Firmware* is a string representing the version and the capabilities of the firmware running on the device (see [Firmware & Features](#markdown-header-firmware-features) for more details)

## Gateways

A device *gateway* is a piece of software that intermediates the communication between the SafeFleet Platform and a family of devices using the same protocol. The main role of a gateway is to translate messages coming from these devices into a set of records having a common format, specific to the SafeFleet Platform.

The gateway can be seen as a *black box*, exposing three interfaces:

 * the interface with devices, which is usually a TCP server implementing devices' own (often proprietary) protocol
 * the *gateway server* interface with the SafeFleet Platform, which is an HTTP server listening for requests coming from the SafeFleet Platform
 * the *gateway client* interface with the SafeFleet Platform, which is an HTTP client pushing data to the SafeFleet Platform
 
The gateway is responsible of keeping a list of all devices that are registered to it.

![Diagram](https://docs.google.com/drawings/d/1x5hGEfHUA1gLS8mMRq68-rWn-smuMFq_cRxi0JuS3Rk/pub?w=426&amp;h=279)

## Device Messages & Records

Vehicle tracking data is transmitted by the device using *messages*. The format of these messages as well as their content and meaning is specific to the device protocol and beyond the scope of this document.

The gateway must transform these messages into *records*. A record is the tracking data atom of the SafeFleet Platform and has a well-defined format and meaning, common to all gateways. A message could generate zero, one or more tracking records.

## Device Settings

The gateway can define a list of settings that affect the interpretation of messages and their translation into records. Values of these settings are individually kept for each of the devices registered with the gateway. The name and the meaning of these settings are to be defined by the gateway.

A setting has the following properties:

 * `name` - an alpha-numeric name (e.g. `speed_factor`)
 * `pretty` - a human-readable textual representation of the setting (e.g. `Speed Factor`)
 * `admin` - a flag indicating whether the setting should only be presented to administrators (and not regular users)
 * `unit` - an optional unit of measurement (e.g. `km/h`)
 * `type` - the data type; it can be an integer, a boolean flag or a list of choices
 * `min` - an optional minimum value, when `type` is integer
 * `max` - an optional maximum value, when `type` is integer
 * `choices` - an optional list of choices, when `type` is a list of choices
 * `min_fw_ver` - an optional minimum firmware version for which the setting is valid
 * `max_fw_ver` - an optional maximum firmware version for which the setting is valid
 * `features` - a list of feature combinations for which the setting is valid (e.g. `CD`, see [Device Features](#markdown-header-device-features))

These settings should never be transmitted to the device itself.

A common example of a device setting is the mapping of the ignition contact to a status word transmitted by the device.

## Chat

Devices can support sending and/or receiving non-tracking messages, usually used for querying or modifying device-side settings. The chat is composed of messages sent by both participants (the device and the SafeFleet Platform or gateway), whose content and meaning is specific to the device protocol.

This *chat* with the devices can be intermediated by the gateway and forwarded to the SafeFleet Platform, or can be held between the gateway and the device, if the gateway implementation decides to handle the chat itself. When relaying the chat to the SafeFleet Platform, the gateway must make sure that the messages are textual (i.e. non-binary), by translating these chat messages, if necessary.

Chat messages are often paired and treated as requests with responses. When relaying the chat to the SafeFleet Platform, this is done automatically; the gateway doesn't need to keep track of a request or wait for a corresponding response.

## Firmware & Features

The firmware string reported by the gateway for each device has a special meaning when it comes to the device features and supported settings. It is expected that the gateway translate the firmware version and capabilities reported by the device into the following format:

    <number><features>/<hw_rev>

where:

 * `number` is the firmware version number made of digits and dots (e.g. `3.14.159`)
 * `features` is a set of case-sensitive letters indicating the features supported by the device (#markdown-header-device-features)
 * `hw_rev` is an optional hardware revision of the device made of any alpha-numeric characters
 
If the device reports its current firmware version and/or features, upon the reception of such a message from a device, the gateway must update the associated stored firmware value accordingly. Otherwise, the firmware value is updated only by the SafeFleet Platform.

### Device Features

Each of the letters that make up the features string indicates a feature (capability) supported by the device, as follows:

 * `B` - *Backup Communication* indicates that a secondary communication link (e.g. a satellite link) is available
 * `C` - *CAN/FMS* indicates that the device can read and transmit FMS data (e.g. *fuel level* or *engine RPM*)
 * `D` - *Driver Identification* indicates that the device can transmit a driver identification key
 * `I` - *Immobilizer* indicates the possibility to immobilize the vehicle on demand, via device chat
 * `M` - *Purpose Button* indicates that the device can transmit the activity purpose (usually *private* or *business*)
 * `P` - *Panic Button* indicates that the device can transmit panic events
 * `T` - *Temperature* indicates that the device can transmit the temperature read from a sensor

### Examples

The following firmware strings are valid:

 * `3.14.159CD/03`
 * `4.28.5.6M`
 * `1.4`


# Recommendations

Given the relatively large number of devices that can be simultaneously connected to the gateway, it is recommended that the core of the server be implemented using an asynchronous (event-based) technology. Threading is highly discouraged when it comes to handling device connections.

The gateway should have a local database used for the persistence of registered devices as well as their attributes and gateway-side settings. All device-related data should be kept in memory while the gateway is running, for the sake of performance.

Most of the device messages are transformed into tracking records, after being parsed. Separately pushing each record to the SafeFleet Platform is highly discouraged; instead, a record buffer should be kept in memory. Since the order of records is important, the buffer should be managed as a queue. The buffer should be flushed whenever a certain size is reached or after a number of seconds have passed since the last flush.

The original raw messages should also be kept in a separate message buffer and be managed in the same way the tracking record buffer is.

The device protocol may offer a way to tell whether a device is online or not. However, it is advised that a device be reported offline after an interval of silence large enough. For example, if a device is supposed to transmit its position at least once every half an hour, it is safe to assume the device has gone offline when not transmitting anything for 35 minutes.

The gateway should keep an internal `emergency` flag which should be set whenever the number of buffered records exceeds a certain limit (e.g. 50000) or any other serious problem that requires intervention occurs. The emergency flag is regularly reported to the SafeFleet servers, allowing administrators to take action.

Knowing that the gateway process could be interrupted at any time due to various causes, the gateway service must be prepared to suspend its execution and resume it without any data loss upon next start. It is therefore recommended that each incoming raw message be persisted locally in a database until it is processed and its reception confirmed by the SafeFleet Platform. Duplicating tracking records is preferable to data loss.


# Constraints

 * The gateway must run on a server with an accurate real date/time, preferably synchronized via NTP.
 * The maximum number of records that can be sent with a single API request by the gateway to the SafeFleet Platform is 5000; however, the recommended batch size is between 100 and 500.
 * The SafeFleet Platform accepts only one request per second from one gateway, in average; a burst of up to 10 requests can however be sent without being rejected.


# Tracking Data Records

A data record represents an object with a set of fields. Two fields must always be present with all records: `imei` and `moment`. Whenever the device sends a message containing values corresponding to any of the following tracking fields, a new tracking record should be built.

All details that come with the message and that have a correspondence in the tracking fields should be mapped to a tracking field.

## Tracking Fields

### imei: string

The `imei` field is the IMEI of the device that generated the record. This field is mandatory.

### moment: string

The `moment` field represents the moment when the tracking data included with this record was sampled by the device. If the device does not transmit timestamps with its messages, the value should be filled in by the gateway using its own current time.

### lat: number

The `lat` field is a floating-point number representing the latitude of the vehicle, in the WGS84 projection.

### lng: number

The `lng` field is a floating-point number representing the longitude of the vehicle, in the WGS84 projection.

### speed: number

The `speed` field is a floating-point number representing the speed of the vehicle, in km/h.

### azimuth: number

The `azimuth` field is a floating-point number representing the azimuth (heading) of the vehicle, in degrees (0-360).

### journey: boolean

Some devices transmit the journey (engine, ignition) status with every message (as opposed to sending only transitions). Use this field when the journey status is available with all (or most of the) device messages. The value `true` signifies that the engine is on.

The SafeFleet platform keeps the current engine state for all known devices. If the engine information is missing from a record, the last reported engine state will automatically be filled in by the system.

Do not mix this field with the `journey_start` field, not even in separate records coming from the same device.

### journey_start: boolean

Some devices transmit a special message when the journey (engine, ignition) status changes (i.e. engine starts or stops). Use this field when these transitions are available to the gateway. The value `true` signifies that the engine was started, while `false` signifies that the engine was stopped.

The SafeFleet platform keeps the current engine state for all known devices. If the engine information is missing from a record, the last reported engine state will automatically be filled in by the system.

Do not mix this field with the `journey` field, not even in separate records coming from the same device.

### driver_key: string

This field represents the key (the identifier) of the driver that currently drives the vehicle. A value of `null` signifies that no driver is identified by the device.

The SafeFleet Platform keeps track of the drivers that are currently associated to each of the known devices. If this field is omitted from a record, the last reported value will automatically be filled in by the system.

At the end of a journey (i.e. when the fields `journey` or `journey_start` are supplied with a `false` value), the system automatically sets the `driver_key` to `null`, preventing records that are outside of a journey to have an automatically-assigned driver. It is possible however to force a driver key even for these records, if the gateway explicitly sets the `driver_key` field.

### second_driver_key: string

This field represents the key (the identifier) of a second driver present in a vehicle. This is particularly useful for trucks that can legally have a designated second driver.

The remarks for the `driver_key` field are also valid for this field.

### rel_odom: number

This is an integer number representing the so-called *relative* odometer of the vehicle, in meters. Devices usually report an internally-based odometer maintained using GPS data, useful when computing the travelled distance. The SafeFleet Platform uses values reported close to the moment of the engine start and stop to determine the distance travelled during a journey.

This field has no meaning as an absolute value and it can be safely reset at the end of a journey.

### abs_odom: number

This is an integer number representing the so-called *absolute* odometer of the vehicle, in meters. Some devices are capable of reporting the real odometer of the vehicle, as reported by the dashboard, usually read from the CAN/FMS transmitted data.

### purpose: string

This field indicates the purpose of the record. Defined purposes are:

 * `null` - unknown purpose
 * `"b"` - *business* purpose
 * `"p"` - *private* purpose

The SafeFleet Platform keeps track of the current purpose of each known device. If this field is omitted from a record, the last reported value will automatically be filled in by the system.

At the end of a journey (i.e. when the fields `journey` or `journey_start` are supplied with a `false` value), the system automatically sets the `purpose` to `null`, preventing records that are outside of a journey to have an automatic purpose. It is possible however to force a purpose even for these records, if the gateway explicitly sets the `purpose` field.

### source: string

This field indicates the source of the tracking data from the record. Defined sources are:

 * `null` - default source (the device itself)
 * `"b"` - *backup* communication (usually a satellite modem

### idling: number

The `idling` field represents the number of seconds of idling passed during the current journey. This field should be reported at the end of the journey. If reported after the end of the journey, it will be ignored.

### event_name: string

Devices can transmit events that occur in traffic. There is a set of defined events, each one identified by its name. For more details, see [Events](#markdown-header-events).

The `event_name` field represents the name of the event.

### duration: number

The `duration` field only makes sense for a record carrying event data and represents the duration of the event, in seconds.

### speeds: number[]

The `speeds` field is a list of speeds sampled with a relatively fast rate, right before an event. Each element in the list represents a speed, in km/h. This field must also be accompanied by the `speeds_interval` field, which represents the sampling interval, in seconds.

This field is used to plot a high-precision speed graph for the event and only makes sense in a record carrying event data.

### speeds_interval: number

This field only makes sense together with `speeds` and represents the interval between successive speed samples.

### speed_limit: number

The `speed_limit` field only makes sense with a record carrying an `overspeeding` event data and represents the speed limit, in km/h.

### input_id: number

Devices can transmit general purpose input states, such as door contacts. The mapping between an input identifier and what it actually represents is defined by the SafeFleet Platform.

The `input_id` field is an integer number representing the identifier number of an input. This field only makes sense together with `input_value`.

### input_value: number

The `input_value` field is an integer number representing the current value of the input (usually `0` or `1`). This field only makes sense together with `input_id`.

### fuel_level: number

This is a floating-point number representing the current fuel level, as transmitted by the device. The actual interpretation of the value (e.g. as a percent or as a raw sensor value) is dictated by corresponding SafeFleet Platform configuration.

### fuel_used: number

This is an integer number representing the total fuel used by the vehicle, in liters. It is used to compute fuel consumption between two points in time. 

### fuel_level_tanks: number[]

In case the of vehicles equipped with multiple fuel tanks, this field allows indicating the fuel level in each tank.

This field should not be used together with `fuel_level`.

### rpm: number

The `rpm` field is an integer number representing the current engine RPM value.

### tacho_status: number

This is the 64-bit tachograph status value, as defined by the FMS standard.

### temp: number

For devices that are equipped with a temperature sensor, this field is a floating-point number representing the temperature, in degrees Celsius.

## Events

The following event names are known by the SafeFleet Platform:

 * `harsh_acceleration` - an acceleration faster than what is normal for the respective vehicle
 * `harsh_brake` - a fast deceleration
 * `impact` - a very fast deceleration, usually as a result of an impact
 * `harsh_cornering` - a sudden turn made with a high speed
 * `panic` - a panic event, usually generated by pushing a panic button
 * `overspeeding` - going above the speed limit
 * `idle` - an idling period
 * `no_gps_signal` - GPS signal lost
 * `no_gsm_signal` - GSM signal lost
 * `imob_on` - immobilizer activated
 * `imob_off` - immobilizer deactivated
 * `no_external_power` - external power supply lost
 * `external_power_reconnected` - external power supply reconnected
 * `low_external_battery` - external power supply below normal voltage
 * `device_sabotage` - device case opened without authorization
 * `unauthorized_door_opening` - vehicle door opened without authorization
 * `unauthorized_tractor_unit_detachment` - tractor unit detached without authorization
 * `unauthorized_tractor_unit_attachment` - tractor unit attached without authorization
 * `authorized_tractor_unit_detachment` - tractor unit detached with authorization
 * `authorized_tractor_unit_attachment` - tractor unit attached with authorization
 * `gprs_traffic_enable` - the mobile internet connection was enabled
 * `gprs_traffic_disable` - the mobile internet connection was disabled
 * `overtemperature` - measured temperature went above a high threshold
 * `undertemperature` - measured temperature went below a low threshold


# API Calls

These following API functions are used for the communication between a gateway and the SafeFleet Platform.

## Parameters

The following parameters are required to perform API calls and are provided by SafeFleet:

 * `url` - the base URL to use for the API requests (includes the HTTP/HTTPS scheme, a hostname, an optional TCP port and the base path)
 * `name` - a unique name given to the gateway instance
 * `secret` - a secret key used to authenticate the gateway

## Protocol & Data Format

All messages exchanged between the gateway and the SafeFleet Platform are represented by HTTP requests and responses. The gateway is in the same time an HTTP client as well as an HTTP server. The API functions corresponding to each of the two roles are documented separately.

When an HTTP message carries data, the data is transmitted as a JSON-encoded payload in the body of the message. Whenever a body is present, the content type is `application/json; charset=UTF-8`. 

All moments are represented as UTC, in the following format: `YYYY-mm-dd HH:MM:SS` (e.g. `"2016-09-23 12:43:59"`).

Exceeding the API limits described in [Constraints](#markdown-header-constraints) results in a `503 Service Unavailable` response.

## Authentication

The gateway must send authentication data with each request, when acting as a client. The following two query arguments must be included with the request, regardless of the HTTP method used:

 * `timestamp` - the current unix timestamp in seconds (e.g. `1475757132`)
 * `signature` - a signature computed as follows:
 
        signature = SHA1(secret + str(timestamp))
     
    The signature is always expressed as a hexadecimal lowercase string (e.g. `da39a3ee5e6b4b0d3255bfef95601890afd80709`).

If any of the two query arguments is missing, the request is considered unauthorized. If the transmitted timestamp differs from that of the server SafeFleet server by more than 300 seconds, the request is considered unauthorized.

The SafeFleet Platform will compute the signature on its behalf, using the transmitted timestamp and the pre-shared secret key; if the transmitted signature differs from the locally computed one, the request is considered unauthorized.

Unauthorized requests are responded with a `403 Forbidden`.

## Gateway Server

The server interface of the gateway must implement a set of API functions as defined below. If the request can be successfully processed, the response from the server should always be `200 OK`.

### GET /devices

Returns a list of all devices registered with the gateway:

    {
        "imei1": {
            "online": boolean,
            "iccid": string,
            "firmware": string
        },
        ...
    }

This function will be called by the SafeFleet Platform at regular intervals to synchronize the list of devices between the systems.

### POST /device

Registers a new device or updates an existing device. The request body format is:

    {
        "imei": string,
        "iccid": string,
        "firmware": string
    }

### POST /device/<imei>/remove

Removes the device with the given `imei` from the gateway.

If no device with the given `imei` is found a `404 Not Found` must be returned by the gateway.

### GET /devices/settings

Returns the definition of all device settings supported by the gateway:

    {
        "<name1>": {
            "admin": boolean,
            "pretty": string,
            "unit": string,
            "type": string,
            "min": number,
            "max": number,
            "choices": [
                {"value": string, "pretty": string},
                ...
            ],
            "min_fw_ver": string,
            "max_fw_ver": string,
            "features": string[]
        },
        ...
    }

The `features` field is a list of strings where each element is a combination of feature letters for which the setting is valid. For example, the `["CD", "P"]` features would make a setting applicable for devices that have both *CAN/FMS* and *Driver Identification*, or for devices that have *Panic Button* support.

### GET /device/<imei>/settings

Returns the current settings for the device with the given `imei`:

    {
        "<name1>": boolean|number|string,
        ...
    }

If no device with the given `imei` is found a `404 Not Found` must be returned by the gateway.

### POST /device/<imei>/settings

Updates the settings of the device with the given `imei`. One or more settings can be updated with a single request. The request body format is:

    {
        "<name1>": boolean|number|string,
        ...
    }

If no device with the given `imei` is found a `404 Not Found` must be returned by the gateway.

### POST /device/<imei>/chat

Sends a chat message to the device with the given `imei`. The request body format is:

    {
        "message": string
    }

If no device with the given `imei` is found a `404 Not Found` must be returned by the gateway.

## Gateway Client

The gateway is expected to call the API functions described below, when the associated events occur.

Each API location contains the `name` of the gateway. If a gateway with the given `name` is not registered with the SafeFleet Platform, or if the [Authentication](#markdown-header-authentication) data is invalid, the response from the SafeFleet server will be `403 Forbidden`.

### POST /gateway/<name>/records

This is the most important API call, used to push tracking records to the SafeFleet Platform.

The expected request body format is:

    [
        {
            "imei": string,
            "moment": string,
            ...
        },
        ...
    ]

Each dictionary in the list represents one tracking record. Records corresponding to different devices can be sent together in a single request. The meaning of the fields in each record dictionary is explained in [Tracking Data Records](#markdown-header-tracking-data-records).

In case the response from the SafeFleet server isn't a `200 OK`, the gateway must consider all records for retransmission.

### POST /gateway/<name>/messages

The SafeFleet Platform does not require raw device messages for its core functionalities. However they can be useful for debugging purposes. This API call is used to push these messages to the SafeFleet servers. Multiple messages coming from different devices can be sent with one request. It is recommended that this function be called every time the tracking records are pushed.

The expected request body format is:

    [
        {
            "imei": string,
            "received_moment": string,
            "body": string,
            "error": string,
            "decoded": {
                ...
            },
            "decoded_pretty": {
                ...
            }
        },
        ...
    ]
    
The fields are as follows:

 * `imei` - the IMEI of the device that generated the message
 * `received_moment` - the moment when the message was received by the gateway
 * `body` - the raw message body (in case of binary messages, a hex encoding should be used)
 * `error` - any error that might have occurred while processing the message (`null` if no error occurred)
 * `decoded` - a dictionary with message decoded data (see below)
 * `decoded_pretty` - a dictionary with human-readable message decoded data (see below)

Decoded data for each message must be provided. The fields present in the decoded dictionary depend strictly on the protocol and the message and are beyond the scope of this document.

Given that the information pushed with these messages is used for identifying faults and for debugging purposes, the decoded dictionaries should contain a field corresponding to all details present in the message. The `decoded` dictionary should contain values of their natural types (e.g. a number for speed), while the `decoded_pretty` dictionary should contain the same fields with string values, already formatted to be presented to the user (e.g. `"65km/h"` for speed).

Lists and other dictionaries can be used inside the decoded content.

### POST /gateway/<name>/chat

Relays a chat message from a device to the SafeFleet Platform. The request body format is:

    {
        "imei": string,
        "message": string
    }

Sending chat messages is a *best effort* communication; no retransmission of the chat message should be done in case the SafeFleet server does not respond with a `200 OK`.

### POST /gateway/<name>/status

The gateway must report its status to the SafeFleet Platform every 60 seconds. The expected request body format is:

    {
        "version": string,
        "messages_per_second": number,
        "records_per_second": number,
        "records_buffer_size": number,
        "emergency": boolean
    }

Fields are as follows:

 * `version` is the current version of the gateway
 * `messages_per_second` is the rate of incoming tracking messages measured since the last status report
 * `records_per_second` is the rate of outgoing tracking records measured since the last status report
 * `records_buffer_size` is the current number of buffered tracking records
 * `emergency` is the emergency flag
 