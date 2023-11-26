## Where is everything hosted?

1. [Scaleway](https://scaleway.com), an EU based cloud service provider, where we run the functions.
2. [koyeb](https://www.koyeb.com), a France based company which which is (somewhat) compareable to railway.app, for the website.
<br>

## Other services?

1. [Sentry.io](https://sentry.io) for crash and error reporting, it's hosted in the US (maybe in the future selfhost)
2. [Cabin Analytics](https://withcabin.com), privacy friendly **web** analytics, hosted in the EU (might be replaced with a similar service in the future)
3. [Firebase AppCheck](https://firebase.google.com/products/app-check), to verify device authenticity, powered by _Google_ (todo: replace)
4. [mCaptcha](https://mcaptcha.org), to prevent website abuse, self hosted (todo: host on VPS or something)


## Why cloud functions?

It seems to be cheaper than using something dedicated, also I wasn't able to figure out container pricing on scaleway.<br>
As I didn't work with cloud functions before, I thought this might be a viable use case? (Correct me if I'm wrong)<br>
BUT, if, for some reason, this project gets traction, I would migrate to something container based.<br>
