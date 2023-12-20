In this section, I'm explaining how the whole project works. I try to keep everything simple and technically correct!

## File creation

The first step is the file creation, for this the app accesses the camera and or microphone of the device. Depending on what you use. 
It will then capture your input and save it to a file after you are done. The files are named with [nanoid]() names to guarantee uniqueness. These files are stored in the app folder. (On Android the images & video files are also saved to the Gallery)

## Hashing

As soon as the file is stored it will be hashed with [SHA-256](https://de.wikipedia.org/wiki/SHA-2) with 256-bit length. I've chosen it because it seems to be quantum secure which would be great. Given that data stored in the IOTA Tangle can be viewed for "eternity".
The whole hashing process happens *on the device*, so don't worry about privacy. For audio and video files a subprocess is used so that the app won't freeze. Please note that you shouldn't close the app in the process!

After having is done the hash and file path are passed to the next stage, the SubmissionPage.

## Signing

Here the hash will be displayed and the file path is used if you want to share the file).
If you now press submit, the app will simply send the hash to the backend, where it will be signed.
For this, the [ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm) algorithm is used, which will sign the hash with the private key of the backend and return it to the app. This is done to prevent other apps from claiming to be this one, as everyone can post anything to Blockchains. 

## Blockchains

After a signature has been applied the data is sent to Originstamp, which is a service that sends the hash to the blockchain. I'm attaching the signature as a comment which allows me to verify the originality later on. Originstamp will now, in turn, submit the data to the Bitcoin and Ethereum chains, which takes approx. 24h. Afterwards you can easily verify if a file has been modified or not.

If you have attached your E-Mail in the settings, it will be sent to the backend, encrypted, and together with the IV attached to a webhook callback. As soon as your data has been persisted, you will get an E-Mail with a document that allows you to verify your file independently of the app. (Note: Signatures can't be verified, so for now try to use the app whenever possible)

## Verifying

### In App

The process is rather simple:
1. You select your file to verify
2. The file is hashed
3. The backend queries Originstamp for submission against the hash
4. If found the app retrieves the stored data
5. Now the app attempts to verify the included signature with the (currently) hardcoded public key in the app
6. If everything is fine the app will tell you so
7. You can view your transaction in a blockchain explorer for further information.

### By Yourself

#### Option 1:
This option uses the Originstamp website, to make sure your file has been submitted there.
> You can't verify if the file has been signed by this app, due to the data signature beeing stored by Originstamp, so proceed with a bit of caution
- Go to [originstamp](https://originstamp.com/verify/)
- Click the image on the right
- Upload your file
- Wait and review the result

#### Options 2:
TODO
For now visit: [docs.originstamp.com](https://docs.originstamp.com/howto/verification_without_OriginStamp.html#prerequisites) and follow the steps there.

### Via the website
- Go to the [website](https://www.decentproof.com/verify.html)s verify page
- Click to upload a document
- Submit the captcha
- View the checkmarks at the bottom changing (it may take some time for large files)