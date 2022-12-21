In this section I'm explaining how the whole project works. I try to keep everything simple and technically correct!

## File creation

The first step is the file creation, for this the app accesses the camera and or microphone of the device. Depending on what you use. 
It will then capture your the input and save it to a file after you are done. The files are named with [nanoid]() names to guarantee uniqueness. These files are store in the app folder. (On Android the images & video files are also saved to the Gallery)

## Hashing

As soon as the file is store it will be hashed with [SHA-3](https://en.wikipedia.org/wiki/SHA-3) with 256 bit length. I've chosen it because it seems to be quantum secure which would be great. Given that data stored in the IOTA Tangle can be viewed for "eternity".
The whole hashing process happens *on device*, so don't worry about privacy. For audio and video files a subprocess is used so that the app won't freeze. Please note the you shouldn't close the app in the process!

After having is done the hash and file path be passed to the next stage, the SubmissionPage.

## Signing

Here the hash will be displayed and the file path is used if you want to share the file).
If you now press on submit, the app will simply send the hash to the backend, where it will be signed.
For this [ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm) algorithm is used, which will sign the hash with the private key of the backend and return it to the app. This is done to prevent other apps claiming to be this one, as everyone can post anything the IOTA tangle. 

## IOTA Tangle

After the signed hash is returned the data to send to the IOTA Tangle is being put together. It includes a version, current date time, the hash and signature. The header for the messages is DecentProofApp:<First-Parts-Of-The-Hash>. And then it will be hex encoded and posted to the IOTA Tangle.
You will get the associated message id (displayed in orange). Click next to it to view it in the Tangle.

## Verifying

The process is rather simple:
1. You select your file to verify
2. The file is hashed
3. The message header is reconstructed by the app to look like this:DecentProofApp:<First-Parts-Of-The-Hash>
4. After this is done the app searches for the message header which fits
5. If found it will attempt to verify the included signature with the (currently) hardcoded public key in the app
6. If everything is fine the app will tell you so
7. You can press next to the message id to view everything in the IOTA tangle.