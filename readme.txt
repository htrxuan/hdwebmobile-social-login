=== HDWebmobile Social Login ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: social login, google login, sign in with google, login, register
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

"Continue with Google" login and signup for your store. Every identity token is cryptographically verified before any account is touched.

== Description ==

HDWebmobile Social Login adds a "Continue with Google" button to your WooCommerce login and registration forms, alongside the normal password login. Customers can sign up or sign back in with one click, without typing a password.

= Key Features =
* "Continue with Google" button on the WooCommerce login page, next to the normal password form
* New visitors get a real WooCommerce customer account created automatically on first sign-in
* Existing customers can connect or disconnect Google from My Account > Account details
* Zero third-party libraries -- token signature verification is done with PHP's own OpenSSL functions

= Technical & Security Highlights =
* **Every Google sign-in verified.** The sign-in token is checked against Google's published keys, plus its issuer, audience (your Client ID), expiry and verified-email flag.
* **Matched by Google account, not email.** Returning visitors are matched by their permanent Google account ID.
* **No silent account linking.** If an account with that email already exists, the customer logs in with their password first and connects Google from My Account.
* **Protected sign-in form,** using Google's recommended cross-site request check.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Google only in this version -- no Facebook, Apple, or other providers
* Requires a free Google OAuth Client ID from Google Cloud Console (a few minutes of one-time setup)

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-social-login/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-social-login/) first so it can be fixed.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-social-login` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Under WooCommerce > HDWebmobile > Social Login, create a Google OAuth Client ID as instructed and paste it in.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Sign-in happens on the My Account login form, separate from the Cart and Checkout, so it works with either.

= Will it work with my theme? =
The Google button is added to WooCommerce's My Account login form, which every WooCommerce-compatible theme supports.

= Does it send data to external services? =
Yes. Google Sign-In is used when a customer chooses to sign in with Google. See the External services section of this readme for what is sent and when.

== How to Use ==

= 1. Get a Google Client ID =
Visit Google Cloud Console's Credentials page, create an OAuth 2.0 Client ID (Web application), and add your site's home URL and the shown redirect URL as authorized origins.

= 2. Configure the plugin =
Paste the Client ID into WooCommerce > HDWebmobile > Social Login and save.

= 3. Customers sign in =
The "Continue with Google" button now appears on your My Account login page.

== External services ==

This plugin connects to Google's sign-in service ("Sign in with Google" / Google Identity Services) to let customers log in or register with their Google account. Nothing is sent to Google until the site owner has entered their own Google OAuth Client ID in the plugin settings.

* **Google Identity Services client script** (`https://accounts.google.com/gsi/client`) is loaded in the visitor's browser on the WooCommerce My Account page, to show the "Continue with Google" button. When a visitor clicks it, Google handles the sign-in and returns a signed identity token (containing the visitor's Google account id, name, email address and email-verified status) to this site. Loading the script also sends Google the usual browser request data (such as IP address and user agent).
* **Google's public signing keys** (`https://www.googleapis.com/oauth2/v3/certs`) are fetched by the server to verify that identity token's signature. This request sends no visitor or site data; the keys are cached according to Google's own cache headers.

This service is provided by Google LLC: [Terms of Service](https://policies.google.com/terms), [Privacy Policy](https://policies.google.com/privacy).

== Screenshots ==

1. The "Continue with Google" button on the My Account login page.
2. The Social Login settings tab under WooCommerce > HDWebmobile.
3. The Connected Accounts section under My Account > Account details.

== Changelog ==

= 1.0.0 =
* Initial release: Google Sign In with full cryptographic identity-token verification, opt-in account linking, My Account connect/disconnect.
