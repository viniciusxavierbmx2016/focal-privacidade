---
lang: en
---

# Focal Privacy Policy

[Português](../) · [Español](../es/)


Last updated: December 24, 2026

This policy explains what data Focal uses, what for, and what you can do. The person responsible for Focal is Vinicius Ribeiro. Contact: viniciusxavierbmx2016@gmail.com.

## 1. Your photos stay on your iPhone

You don't need an account to use Focal. Photos, edits, and filters are processed and stored only on your iPhone. None of this is sent to us or to anyone else. A Focal account is optional and is used only to unlock in the app the Pro you bought on the website (section 5).

The camera is used to take photos. The Photos library is used only when you ask, to import or save a photo.

If your iPhone backup is turned on (iCloud or computer), Focal's data is included in it, like any other app's. That backup belongs to your Apple account, and we have no access to it.

## 2. What leaves your iPhone through the Meta kit (from version 1.3)

We use Meta's measurement kit (Facebook SDK) to find out which ads brought people to Focal. It sends Meta:

- when the app is installed and opened;
- when a free trial starts and when the first payment of a subscription happens: amount, currency, product, plan (monthly, annual, or annual in installments), and offer type. Since version 1.6.1, the first payment of subscriptions started in the app from that version on goes through the Focal server (section 3), not through the kit; earlier ones and those made outside the app still go through the kit. The kit does not send renewals;
- technical information about the device (for example model, iOS version, language, and time zone), the kit's own crash reports, the IP address, and an anonymous identifier created by Meta's kit itself;
- Apple's advertising identifier (IDFA), only if you tap "Allow" on the tracking prompt.

We never send photos, edits, name, email, contacts, or precise location.

## 3. The Focal server: measuring subscriptions

Focal has its own server, only to find out which ads lead to subscriptions. Apple notifies this server of the events of all Focal subscriptions. Since version 1.6.1, the app also sends it a registration right after the purchase (or at the next launch, if there is no network). With both, the server sends Meta the first payment and the renewals of subscriptions started in the app from that version on. For all other subscriptions, the server keeps only the number of each Apple notice and the time it arrived, for 40 days, with nothing that links them to you.

The server stores:

- the Apple transaction number, the plan, the amount, the currency, the offer type, whether it is a test purchase, the dates, and, if any, the refund record;
- a random tag created for each purchase, with no name or email, that links Apple's notice to the registration;
- the anonymous identifier from Meta's kit and your answer to the tracking request;
- the IDFA, only if you tapped "Allow," and for at most two hours;
- technical information about the device (for example model, iOS version, language, and time zone). The full set, only with "Allow" and for at most two hours; after that, or without "Allow," only the app version and the iOS version.

With each charge, the server sends Meta: whether it is the first payment or a renewal, the amount, the currency, the plan, the offer type, the date, whether it is an Apple test purchase, the transaction number (so the same charge is not counted twice), the kit's anonymous identifier, and the device information. The IDFA, the tracking permission, and the full device information go only with a payment made at the time of purchase. The end of the free trial and renewals go without them, as if tracking had not been allowed, because you can change that choice in Settings later. The purchase tag and the IP address are not sent to Meta.

The anonymous identifier and the IDFA are stored encrypted. The server does not receive photos, edits, name, email, contacts, or precise location. Like any website, it receives the IP address of each request and uses it only to limit the number of requests per minute: the IP is not stored in the database and is not sent to Meta.

## 4. The website focalpro.com.br

On the Portuguese page of the website, the Meta Pixel loads on every visit, to learn which ad the visit came from, whether you tapped the App Store button, and whether you sent the form before the checkout (section 5). For this, the site stores in your browser:

- its own visitor ID: a random code in the `focal_v` cookie, from focalpro.com.br, for up to 400 days. It links visits from the same browser, without saying who you are;
- where the visit came from: the ad or campaign code and the utm tags in the link, and Meta's click identifier (fbclid);
- Meta's `_fbp` and `_fbc` cookies, for up to 90 days.

With each visit, the pixel and the accounts server (section 5) send the event to Meta with the IP address, the browser, the page, the click identifiers (fbp, fbc, and fbclid), and the visitor ID only as a cryptographic hash. Of the visits, the server keeps only how many there were per day and per ad. The tap on the checkout does not go to Meta: it is only stored on the accounts server.

If you don't want this, tap "Decline" ("Recusar" on the Portuguese page) on the cookie notice, or later tap "Cookies" in the site footer. From then on, in this browser, the pixel does not load, the site sends nothing more to Meta or to the accounts server, and the cookies above are deleted. What was sent before "Decline" stays with Meta, for the period Meta sets. On the English and Spanish pages of the website, the pixel loads, and the site stores what is listed above, only if you tap "Accept".

The site also counts how many taps each ad got on the App Store button, without cookies and without storing your IP or any data that identifies you. The link to the App Store carries a campaign tag, which Apple uses to show us aggregated numbers, without identifying you.

## 5. Purchase on the website and your Focal account

You can subscribe to Focal Pro on the website, with payment handled by ApplyFy, or by Hotmart on the English and Spanish pages, and sign in to a Focal account in the app. The account exists only for this: to unlock in the app the Pro bought outside the App Store. If you subscribe through the App Store, you still don't need an account.

On the Portuguese page of the website, before the checkout, a form asks for your name, email, phone number (WhatsApp), and CPF (the Brazilian taxpayer number). With them, the ApplyFy checkout arrives already filled in. They are also used to link your free trial to the ad that brought you and to contact you about your access to Pro. The accounts server stores the name, email, and phone number encrypted. To find the right purchase, it also stores a cryptographic hash of the email, the phone number, and the CPF, made with a secret key. The CPF is stored only this way, never as text. From the tap on the checkout and the form, the server also stores the chosen plan, the page, where the visit came from, the click identifiers, and the visitor ID, plus the IP address and the browser, encrypted and only for 30 days. The form has a box, unchecked, to receive news by email: we send news only if you check it.

When you buy on the website, ApplyFy processes the payment (we do not see your card) and notifies the Focal accounts server (conta.focalpro.com.br), which stores:

- your name, email, and phone number, as given at purchase, encrypted;
- the plan, the amount, the discount, the coupon, the payment method, the dates, and the subscription status (trial, active, canceled, refunded);
- where the purchase came from: the campaign tags in the link (for example a partner's code) and, if you arrived through a Meta ad, the identifiers of that click, encrypted;
- whether you agreed to receive news emails.

On the English and Spanish pages, Hotmart processes the payment. We do not see your card there either. From what Hotmart tells us, the accounts server stores your name and email, encrypted; the plan, the amount, the currency, the country of the purchase, the dates, and the subscription status; and the ad code and the tap identifier carried in the checkout link. Your phone number and ID document are not stored.

When you send the form, when the 7-day free trial starts, and at the first payment of each subscription, the site and the accounts server notify Meta, to measure our ads. Renewals are not sent. Sent with it: your email, phone number, and name, only as cryptographic hashes, which Meta compares with its own to find out whether an ad brought you; the country; the IP address and the browser used on the site; the ad click identifiers (fbp, fbc, and fbclid), if you arrived through one; the visitor ID, also as a hash; the address of the page, with none of your data; the date; and, at the first payment, the amount and the currency. The site and Focal's servers never send Meta your CPF or any other payment details. "Decline" on the site (section 4) turns off the site's notices, the form's included. The free trial and first payment notices come from the accounts server, with the purchase data; to object to them, write to the email at the top.

To sign in to the account through the app, you choose Apple, Google, or email with a code. From Apple or Google we receive an identifier for your account and your email (Apple may send an address that hides yours). The identifier is stored only as a cryptographic hash, which cannot be reversed, and the email is stored encrypted. To send the "Activate my Focal" link and the sign-in codes, we use the email service Resend. When you sign in to the account, we also store the model of your iPhone, to show the list of connected devices. It is deleted together with the account. Only the person responsible for Focal accesses this data, through a panel with a login, and every access is logged.

You can delete your account at any time in the app, under Settings → Delete account. This deletes your name, email, phone number, sessions, and the link to Apple or Google; if you signed in with Apple, we also ask Apple to undo the link. Sales records (the sale number at ApplyFy or Hotmart, the plan, the amount, the coupon, and the dates) are kept, without your name, email, or phone number, for accounting. Deleting the account does not cancel the subscription: to cancel, use the link ApplyFy sends in the purchase email, cancel in your Hotmart account if you bought through it, or write to the email at the top.

## 6. What we use it for

To learn which ads work and improve our ads, and for purchases on the website: filling in the checkout with the form data, contacting you about your access, unlocking Pro in the app, and sending the activation link and sign-in codes. News emails, only if you checked that you accept them. We do not sell your data and we do not show ads inside Focal.

## 7. Tracking: the choice is yours

When you open Focal for the first time, your iPhone may ask whether you allow tracking.

- If you tap "Allow," the IDFA is sent along with the kit's events and with the first payment sent at the time of purchase, and Meta may link this data to data from other apps and websites to measure ads.
- If you decline, the IDFA is not sent. Events keep going without it, and Meta receives the information that you did not allow tracking.

You can change this at any time in iPhone Settings → Privacy & Security → Tracking. The Focal server only uses the IDFA and the full device information at the time of purchase, so turning tracking off also applies to the charges that follow.

## 8. Who we share with

- Meta Platforms, through the measurement kit, Focal's servers, and, on the website, the Meta Pixel (section 4). Meta's use of the data follows its own policy: https://www.facebook.com/privacy/policy
- Apple: subscriptions are made through the App Store. Payment data stays with Apple, and we do not see your card.
- ApplyFy, which processes payments made on the website and notifies us of each purchase. ApplyFy's use of the purchase data follows its own policy.
- Hotmart, which processes payments made on the English and Spanish pages of the website and notifies us of each purchase. Hotmart's use of the purchase data follows its own policy.
- Resend, which sends the account emails (the activation link and the sign-in codes).
- Apple and Google, when you sign in to the account with them: they learn that you signed in to Focal.
- Cloudflare, which hosts Focal's servers and stores their data on our behalf.

We do not share with anyone else. The servers' data is stored outside Brazil, at Cloudflare, and the data sent to Meta may also be processed outside Brazil, according to each company's data protection terms.

## 9. How long we keep it

On the iPhone, data stays until you delete the photo or the app. Deleted photos go to Focal's trash and are permanently removed after 30 days. Deleting the app deletes everything in it.

At Meta, data stays for the period set by Meta. Deleting the app does not delete what Meta has already received.

On the Focal server, each piece of data is kept for 13 months after its last use (the last send to Meta, or the registration, if no charge comes in), and then it is deleted automatically; the IDFA and the full device information, for at most two hours. Deleting the app does not delete what the server has already received. To ask us to delete it sooner, write to the email at the top with the order number (Order ID) shown on your Apple receipt.

On the accounts server, the account data is kept as long as the account exists: until you delete the account in the app or ask us to delete it. The data from the checkout tap and the form of those who started the free trial is kept like the purchase data: as long as the account exists, or until you ask us to delete it. For those who did not start the trial, the form, the checkout tap, and the record of the order opened at checkout are deleted automatically after 90 days. The exception: if you checked the news box, your registration stays until you leave the list, through the link in every news email or by asking at the email at the top; after that, we delete it within 90 days. The IP address and the browser are deleted automatically after 30 days. Payment notices received from ApplyFy are kept encrypted for 40 days, and an unused app session expires after 90 days.

## 10. Legal basis (LGPD)

- Tracking with the IDFA: your consent (the "Allow").
- On the Portuguese page of the website, the Meta Pixel, the visitor ID, where the visit came from, and the events sent to Meta: our legitimate interest in measuring our ads, with "Decline" always at hand (section 4). On the English and Spanish pages: your consent (the "Accept").
- Measurement without the IDFA, in the app and on the server: our legitimate interest in measuring our ads, with the minimum of data.
- Subscriptions, purchase on the website, the Focal account, and the form before the checkout, for filling in the checkout and contacting you about your access: the performance of the contract and of the steps before it, at your request.
- News emails: your consent (the box checked in the website form or at purchase).
- The origin of the purchase on the website, the ad click identifiers, linking the form and the free trial to the ad, and the form, free trial, and first payment notices to Meta (with the email, phone number, and name as cryptographic hashes, the IP, and the browser): our legitimate interest in measuring our ads.

## 11. Your rights

Under the LGPD, you can request confirmation, access, correction, deletion, information about sharing, and objection to measurement done under legitimate interest, as well as withdraw your consent. Write to the email above. Objection applies to the server data; for the kit's events, the way is to decline tracking and use Meta's channels. On the website, "Decline" on the cookie notice already works as the objection, in that browser.

If you bought on the website, filled in the form before the checkout, or have a Focal account, we find your data by the email of the purchase, the form, or the account, and you can also delete the account in the app itself. If you subscribed through the App Store and have no account, neither the app nor the measurement server stores a name or email, so we cannot always tell which data is yours. To stop tracking, use the iPhone setting. For data held by Meta, you can also use Meta's channels. You can also file a complaint with the ANPD (Brazil's national data protection authority).

## 12. Children

Focal is not made for children under 13. If you think a child has used the app and you want something deleted, contact us.

## 13. Changes

When this policy changes, the date at the top changes with it.
