### Common case

It is suggested to use [Flipper Authenticator Companion](https://github.com/akopachov/flipper-zero_authenticator-companion) app to import tokens from Google Authenticator, Bitwarden, Aegis Authenticator, FreeOTP+ Authenticator or 2FAS Authenticator as it has built-in support for those authenticators. Also it has support of URI list file import, which some authenticators can export tokens as. So before trying some manual or 3rd party approaches try to use [Flipper Authenticator Companion](https://github.com/akopachov/flipper-zero_authenticator-companion) app first.

If [Flipper Authenticator Companion](https://github.com/akopachov/flipper-zero_authenticator-companion) app doesn't support your authenticator, then it depends on whether another authenticator app allows you to get plain token secret somehow or not. If it allows then you may take that secret and just add it to Flipper Authenticator [as usual](https://github.com/akopachov/flipper-zero_authenticator/wiki/How-to-add-new-token%3F).
If another app does not allow you to get plain token secret then unfortunately there is nothing what Flipper Authenticator can do on this. Details may depend on concrete app but in any case - plain token secret is a thing which you need to get somehow to be able to use Flipper Authenticator.

## Manual 3-rd party approaches

### Google Authenticator

You may use [this tool](https://github.com/krissrex/google-authenticator-exporter).
If you want things fast & easy you can follow the steps of this [repository](https://github.com/IadRabbit/FlipperZero_Authenticator_Import).

> [!NOTE]
> Please, keep in mind that I'm not an author or maintainer of this tool, I just heard from other people that it does work. So I do not accept any responsibility for that. In case of issues, questions or concerns please contact author\maintainer of this tool directly.

### Authy

You may use [this](https://gist.github.com/mkyrychenko/6d3d2bcfdafeaeaae09ae81eb285af90), [this](https://gist.github.com/gboudreau/94bb0c11a6209c82418d01a59d958c93) or [this](https://github.com/alexzorin/authy/releases/latest) approach. 

> [!NOTE]
> Please, keep in mind that I'm not an author or maintainer of these approaches, I just heard from other people that they do work. So I do not accept any responsibility for them. In case of issues, questions or concerns please contact author\maintainer of these approaches directly.