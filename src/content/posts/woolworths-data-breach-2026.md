---
title: "The Woolworths breach: 14 million records, a shut-down online store, and what to do now"
description: "A deep dive into the December 2026 Woolworths cyber attack: what was taken, what we know and don't about the cause, why name-plus-birthday data is dangerous, and a practical checklist to protect yourself."
pubDate: 2026-12-09
tags: ["data-breach", "australia", "privacy", "cybersecurity"]
draft: true
---

*As of 9 December 2026. This is a live incident and the details are still changing. Everything here comes from Woolworths' public statements and news reporting.*

In the first week of December, Australia's biggest supermarket went from "unusual activity" to a full online shutdown in five days. If you've ever had an Everyday Rewards card or shopped online with Woolworths, this one is probably about you.

## What happened, day by day

- **Thursday 3 December, night:** Woolworths detected unusual activity.
- **Friday 4 December:** It confirmed criminals had accessed a customer database holding about **14 million Australian member and customer records**. It took the database offline and restricted the Everyday Rewards app and website. CEO Amanda Bardwell then told customers that some data had been stolen. She said there had been no ransom demand and that Woolworths' policy is not to pay ransoms.
- **Monday 7 December:** Guardian Australia reported, based on screenshots it had seen, that someone on the dark web claimed to be selling 93 GB of Woolworths customer data, including 10.3 million records with both an email and a phone number. Woolworths said a sample had been published online but that it hasn't verified the data.
- **Tuesday 8 December:** Woolworths found potential unauthorised activity across **additional systems** and shut down online shopping for Woolworths, Big W and Milkrun across Australia and New Zealand, plus Everyday Rewards. Stores stayed open. Its shares were down about 2.5% by the close.
- **Wednesday 9 December:** Online shopping is still down, outstanding orders are being refunded, some gift cards can't be redeemed, and Woolworths is working with the Australian Signals Directorate, the National Office of Cyber Security and outside experts.

## What was taken

Per Woolworths, the database included:

- First name and surname
- Date of birth
- Home address
- Email address
- Phone number
- Everyday Rewards card number

Woolworths says it did **not** include credit card details, bank details, passwords or government ID such as driver's licences and passports. New Zealand customers weren't in the original database, though Woolworths hasn't yet said whether that still holds after the second incident.

Two numbers to keep straight. **14 million is records, not people.** Woolworths is still working out how many people are affected. **10.3 million is a seller's claim**, and nobody has verified it.

## What caused it

**Woolworths hasn't said.** We don't know how the attackers got in, who they are, or whether Tuesday's "additional systems" activity is the same attack spreading or a new one.

What's been said by others is speculation, so read it that way:

- James Calder, national cyber lead at Scyne, told the ABC he thinks the attacker likely had help from an AI agent, pointing to a rise in "agentic intrusion frameworks". He also thinks Tuesday's shutdown is more likely the same attack than a second one.
- It came in a cluster of Australian retail incidents. On 2 December, Dan Murphy's (owned by Endeavour Group, which split from Woolworths in 2021) found unauthorised access to its My Dan's membership platform, affecting less than 0.5% of members. Coles reported its own incident in November. In mid-November some customers reported Woolworths gift cards being drained, but the ABC reported no established link to the breach.
- It isn't Woolworths Group's first. Its MyDeal subsidiary lost data on 2.2 million customers in 2022, after an attacker used compromised credentials.

When the cause comes out, I'll update this post. In most large breaches like this the answer turns out to be boring: stolen or reused credentials, a third-party supplier, or an exposed system nobody was watching.

## Why this data is dangerous even without passwords

"No passwords or card details" sounds reassuring. It shouldn't be very reassuring. **Name + date of birth + address + phone + email** is exactly the kit a scammer needs to sound legitimate:

- **Convincing phishing.** "Hi Sam, your Everyday Rewards points expire tonight" lands very differently when it has your real name, card number and suburb.
- **Impersonation calls.** Your date of birth and address are the "security questions" many companies still use to check it's you.
- **SIM swap and account takeover.** With your details, someone can try to convince your phone company to move your number to their SIM, then intercept SMS codes for your bank and email.
- **Identity fraud.** It's not enough on its own to open a loan without ID documents, but combined with data from other breaches (Optus, Medibank, and now Australia Post's), it adds up.
- **Points theft.** Your rewards card number plus your details can be enough to target your points balance.

And it never expires. You can change a password. You can't change your birthday.

## How to protect yourself: a checklist

**Today**

1. **Treat every "Woolworths" or "Everyday Rewards" message as suspicious.** Woolworths says it will never message you asking for your password or banking details. Don't click links in texts or emails about your account, points, refunds or "verification". Open the app or type the website address yourself.
2. **Expect refund scams.** With online orders being refunded right now, fake "claim your refund" messages are the obvious next move. Real refunds go back to your original payment method automatically.
3. **Change your Woolworths password if you reuse it anywhere,** even though passwords weren't in this database. Then change it on every other site where you used the same one.

**This week**

4. **Turn on multi-factor authentication** for your email, bank, myGov and phone carrier account. Use an authenticator app where you can rather than SMS.
5. **Ask your phone carrier for a port-out PIN or extra account verification.** This is the main defence against SIM swaps.
6. **Check whether your email has appeared in other breaches** at haveibeenpwned.com. Combined breaches are what make identity fraud work.

**If you want extra protection**

7. **Get a free credit report** from Equifax, Experian or illion and check for accounts you don't recognise.
8. **Consider a credit ban** with all three bureaus if you see anything odd or you're especially worried. It's free and stops anyone taking out credit in your name for 21 days, and you can extend it.
9. **Report scams** to Scamwatch, and contact **IDCARE (1800 595 160)**, a free government-funded identity support service, if you think your identity is being misused.

## The bigger lesson

Loyalty programs collect a surprising amount for a discount on bread: your birthday, address, phone and a record of everything you buy. Every company that stores that is one bad week away from this. Australian law already requires companies to destroy personal information they no longer need. Breaches like this are why regulators and experts keep asking whether retailers should be collecting this much in the first place.

For individuals, the defence is the same as always. Assume your details are out there, and make sure details alone aren't enough to get into anything that matters.

## Sources

- [BleepingComputer: Woolworths discloses data breach affecting up to 14 million Australians](https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/)
- [ABC: Woolworths warns of scams after data breach](https://www.abc.net.au/news/2026-12-05/woolworths-warns-of-scam-attacks-after-customers-data-leaked/107465300)
- [ABC: Woolworths shuts down online shopping after further cybersecurity incident](https://www.abc.net.au/news/2026-12-08/woolworths-shuts-down-website-over-cyber-incident/107475488)
- [ABC: online orders refunded as Woolworths stays offline](https://www.abc.net.au/news/2026-12-09/woolworths-outage-continues-online-orders-refunded-after-hack/107477406)
- [DEV Community: Woolworths customer data offered for sale](https://dev.to/hackerme/woolworths-data-breach-customer-data-offered-for-sale-6-checks-for-site-owners-22mg)
- [Cybersecurity News: Woolworths takes online shopping offline](https://cybersecuritynews.com/woolworths-takes-online-shopping-offline/)
- [Open Class Actions: Woolworths breach overview](https://openclassactions.com/news/data-breaches/woolworths-australia-data-breach-everyday-rewards-2026.php)
- [The New Daily: Dan Murphy's breach](https://www.thenewdaily.com.au/themoneyedition/companies-that-matter/2026/12/04/dan-murphys-loyalty-members-targeted-in-data-breach)
- [Stuff: questions remain over Kiwi customer data](https://www.stuff.co.nz/nz-news/361068830/woolworths-website-still-down-existing-grocery-orders-cannot-be-fulfilled)
- [Bitdefender: Woolworths breach may be Australia's biggest](https://bitdefender.com/en-us/blog/hotforsecurity/data-breach-woolworths-australia-14-million-customers-exposed)
