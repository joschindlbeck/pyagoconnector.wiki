# Welcome to the pyagoconnector wiki!

*****Work in progress - expect error & other trouble*****

## How it works
pyagoconnector creates a simple UDP Server as separate thread that is listening to messages from AGOpenGPS. The server is created with the IP address of the host and port 8888.
As AGO organizes its UDP messages in PGN (parameter group numbers), the PGNs the connector is listening can be configuered in the pgn_definition.json file.

## Settings in AGOpenGPS
UDP must be set on and the 
