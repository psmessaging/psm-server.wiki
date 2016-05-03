
# Welcome to Private Social Messaging Server Project

1. [Overview](#overview)
2. [A Layer On Top of a Social Network](#a-layer-on-top-of-a-social-network)
3. [Using PSM Facebook Client With PSM Server](#using-psm-facebook-client-with-psm-server)
4. [Keeping Your Post Private From Social Networks](#keeping-your-post-private-from-social-networks)
5. [Having More Than One Check-in Location](#having-more-than-one-check-in-location)
6. [Other Uses](#other-uses)

## Overview
This project allows you to use just about any social network to post private messages among your regular social network posts.  Such as posting a message on your Facebook wall that actually is two different messages.  You post one message to Facebook while you post another message to the PSM Server.  As you browse your Facebook wall, using a PSM Client, you can see both messages.  One message resides on Facebook while the other resides on your own server, keeping the message private to Facebook entirely and available only to those who use a PSM Client.

## A Layer On Top of a Social Network
By using PSM you are essentially creating a social network layer between the user and a social network that makes it possible to add additional features to your own social network client without waiting for Facebook, etc... to create these features.  This is possible by how PSM integrates with a social network and stores the unsupported feature data on your own server, yet it is still visible in the regular flow of the social network.

## Using PSM Facebook Client With PSM Server
When posting an update/photo/check-in, the PSM Facebook client asks the user for two updates, one for Facebook and one for PSM.  When you post the message with the PSM Facebook Client you post the first update to Facebook and retain the second update on a PSM Server.  When the user views the wall, they will see two updates, the one from Facebook and the one from the PSM Server.  It doesn't have to be an update, it can be a photo, audio file, message, location, etc... just about anything, even if Facebook doesn't support it. 

An example PSM Facebook Client can be found at: [[https://github.com/psmessaging/psm-android]]

## Keeping Your Post Private From Social Networks
PSM will keep your data private from a social network by withholding it from ever being posted on a social network itself, it is retained on the PSM Server to be viewed later by the PSM Client.  But it is kept within the normal social network flow.

## Having More Than One Check-in Location
If you use a PSM Client that interfaces with Foursquare, you can choose one check-in location to show publicly on Foursquare, while your PSM client can show an actual check-in location.  Giving you some privacy from people who are trying to see everywhere you are going.  There is also a way to have the Foursquare check-in expire on the PSM Server after a certain amount of time or, if you are using the PSM Client, you can delay the Foursquare check-in for a specified amount of time.

## Other Uses
I'm sure you can find other uses for this PSM Server and a PSM Client, but by having two messages posted at the same time and retrieving the two messages in the normal flow of a social network, it gives you the ability to keep your social network messages private from social networks and kept private on a PSM Server.