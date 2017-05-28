THIS DOCUMENT IS A WORK IN PROGRESS AND IS NOT INCOMPLETE

# intro

while `musikbox` is a rather complete frontend for `musikcube`, it only appeals to a very niche audience. most users prefer point and click, drag and drop user interfaces on the desktop. additionally, in recent years, there has been a significant paradigm shift from thick desktop clients to thin web clients and native mobile apps. 

the `musikcube` backend library is written in `c++`, making it somewhat difficult to integrate with other programming languages and environments. it does, however, have an extensible plugin architecture. this plugin architecture was utilized to expose a language-agnostic, platform-agnostic, "connected" api layer that uses websockets for real time, bidirectional client/server communication, and http for streaming audio data. 

# on security

before going any further it's necessary to address security. **it's important to understand that, out of the box, the remote api should not be considered safe for use outside of a local area network**. the websockets service only supports a simple password challenge, and the audio http server only supports `Basic` authorization. additionally, these two services do not use ssl or tls. 

this can be addressed, somewhat, by using a reverse proxy to provide ssl termination. details for doing this can be found at [ssl-server-setup](https://github.com/clangen/musikcube/wiki/ssl-server-setup). while this certainly improves things, you exercise caution if expose your setup over the internet. 

# websocket message format

# authentication

## websocket authentication

## http authentication

# websocket messages

# http urls