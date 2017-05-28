THIS DOCUMENT IS A WORK IN PROGRESS AND IS NOT INCOMPLETE

# intro

while `musikbox` is a rather complete frontend for `musikcube`, it only appeals to a very niche audience. most users prefer point and click, drag and drop user interfaces on the desktop. additionally, in recent years, there has been a significant paradigm shift from thick desktop clients to thin web clients and native mobile apps. 

the `musikcube` backend library is written in `c++`, making it somewhat difficult to integrate with other programming languages and environments. it does, however, have an extensible plugin architecture. this plugin architecture was utilized to expose a language-agnostic, platform-agnostic, "connected" api layer that uses websockets for real time, bidirectional client/server communication, and http for streaming audio data. 

# on security

