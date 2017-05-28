THIS DOCUMENT IS A WORK IN PROGRESS AND IS INCOMPLETE

# intro

while `musikbox` is a rather complete frontend for `musikcube`, it only appeals to a very niche audience. most users prefer point and click, drag and drop user interfaces on the desktop. additionally, in recent years, there has been a significant paradigm shift from thick desktop clients to thin web clients and native mobile apps. 

the `musikcube` backend library is written in `c++`, making it somewhat difficult to integrate with other programming languages and environments. it does, however, have an extensible plugin architecture. this plugin architecture was utilized to expose a language-agnostic, platform-agnostic, "connected" api layer that uses websockets for real time, bidirectional client/server communication, and http for streaming audio data. 

# on security

before going any further it's necessary to address security. **it's important to understand that, out of the box, the remote api should not be considered safe for use outside of a local area network**. the websockets service only supports a simple password challenge, and the audio http server only supports `Basic` authorization. additionally, these two services do not use ssl or tls. 

also, the server password is currently stored **in plain text** in a settings file on the local machine.

this can be addressed, somewhat, by using a reverse proxy to provide ssl termination. details for doing this can be found at [ssl-server-setup](https://github.com/clangen/musikcube/wiki/ssl-server-setup). while this certainly improves things, you exercise caution if expose your setup over the internet. 

# websocket message format

messages sent between the websocket client and server are simple `json` blobs with the following format:

```
{ 
    "name": "[name_of_message]",
    "id": "[unique_message_id]",
    "type": "[request|response|broadcast]",
    "options" {
        /* map of arguments */
    }
}
```

note that there are three types of messages: `requests`, `responses` and `broadcasts`. if one end of the connection sends a `request`, the other side of the server must send a `response` with the originating message's request `name` and `id`. `broadcast` messages are fire-and-forget and should not be responded to.

the rest of the message structure should be straight forward. 

# authentication

authenticating with the websocket and http servers are straight forward.

## websocket authentication

immediately after connecting to the websocket server, the client must send an `authenticate` message as follows:

```
{
    "name": "authenticate",
    "type": "request",
    "id": "[generated_id]",
    "options": { }
}
```

upon successful authentication the server will send a response as follows:

```
{
    "name": "authenticate",
    "type": "response",
    "id": "[original_request_id]",
    "options": {
        "authenticated": true
    }
}
```

if an incorrect password is supplied by the client, the server will terminate the connection immediately.

## http authentication

authentication against the streaming http server uses [basic http authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). that means every request against the server requires a header like the following:

`Authorization: Basic <credentials>`, where `<credentials>` is the base64 encoded string `username:password`. in the case of the streaming audio server, the `username` is always `default` and the password is the same password used in the websocket service.

for example, if the password is set to `mypassword`, `<credentials>` will be the base64 encoded value of `default:mypassword`, which is `ZGVmYXVsdDpteXBhc3N3b3Jk`. so the entire auth header will be:

`Authorization: Basic ZGVmYXVsdDpteXBhc3N3b3Jk`

if the auth header is not present, or the username or password are incorrect, the server will respond with an `http 401 (unauthorized)`. 

# websocket messages

## broadcasts (server to client)

### play_queue_changed
### playback_overview_changed

## broadcasts (client to server)
none

## requests (server to client)
none

## requests (client to server)
### get_environment
### get_playback_overview
### pause_or_resume
### stop
### previous
### next
### set_volume
### seek_to
### seek_relative
### toggle_shuffle
### toggle_repeat
### toggle_mute
### play_at_index
### play_all_tracks
### play_tracks
### play_tracks_by_category
### query_category
### query_tracks
### query_albums
### query_tracks_by_category
### query_play_queue_tracks

# http urls

## audio data

if you're writing a streaming audio client (not just a playback remote), you can request audio data from the server. there are two ways to request audio data:

1. **source audio data**: this will stream the file as-is from your library. that is, a flac file will be sent as flac, an mp3 file will be sent as mp3, ogg as ogg, etc. no transformation or downsampling will be performed. 
2. **downsampled audio data**: source audio will be transcoded, on demand, to mp3 with the specified bitrate. 

**important**: the first time an transcoded audio file is requested, it is downsampled in real-time, therefore cannot be seeked. that means that any requests with `Range` headers will be rejected with `http 416`. as soon as the initial transcode has completed, the result will be cached to disk, and subsequent requests can be seeked. 

the format of the url is as follows:

`http://host:port/audio/external_id/<external_id>?bitrate=xyz`

**note1**: the value for the track's `external_id` can be obtained in the websocket metadata queries described above.

**note2**: the transcoder will only run if the `bitrate` parameter is present and valid. otherwise, no downsampling will be performed, and the requested file will be returned without transformation. 