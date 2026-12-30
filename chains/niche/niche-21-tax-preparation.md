# Niche chain 21: Tax Preparation

- Purpose: A worked example of how to set up SuiteDash for a tax preparation business.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

The architect library covers bookkeeping and tax preparation inside its accounting and tax chain, now carried in full by [niche chain 01, Accounting / CPA](niche-01-accounting-cpa.md). Read that chain alongside this one.

> **Based on:** [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [service-funnel](../generic/generic-01-service-funnel.md)

## When this chain fits

This fits a small tax practice, such as an enrolled agent and CPA practice with two preparers who sign returns and a seasonal client coordinator. The example practice is in the United States. It prepares individual returns each season, prepares business returns such as S corporation returns, and helps clients respond to IRS notices.

The overall journey is a January invitation to returning clients or an inquiry from a new client, a fit decision, a signed engagement letter, an organizer and uploaded documents, preparation and review, the fee and payment, the signed e-file authorization, filing and acceptance, and delivery of the return. If documents arrive too late, the path branches to an extension.

Three workflows cover that journey. The individual return each season is the core seasonal service, and it creates the engagement letter pattern, the tax year folders, the document reminders, and the seasonal invitation that the business return reuses, so it is the recommended first build. The S corporation return differs in the client, a Company signed for by an officer, in the deadline, March 15, in payment, half on signing and half on acceptance, and in delivery, which includes a K-1 for each shareholder. IRS notice help differs in the entry, a secure notice upload, in the deadline, which comes from the notice date, and in payment, a review fee followed by a quoted response.

## How this kind of business usually runs

- Return preparation is seasonal. Invitations go out in January, and documents arrive through March.
- Fees rise with itemizing, investments, a business, or rentals. Practices quote the exact fee before payment, and payment usually comes before filing.
- The rules for practice before the IRS, in Circular 230, require due diligence, including reasonable inquiries when information looks incorrect, incomplete, or inconsistent. A written engagement letter is a recommended best practice.
- Form 8879, the IRS e-file signature authorization, must be signed before the return is filed. The preparer keeps it for 3 years from the due date or the IRS received date, whichever is later. The form itself comes from the tax software.
- Under Section 7216, a preparer may not use or disclose return information for anything other than preparing the return without the taxpayer's separate written consent in the required format.
- Paid preparers must complete Form 8867 for returns claiming the earned income credit, the child tax credit, the American opportunity credit, or head of household status, and keep it for 3 years.
- An extension, Form 4868 for individuals or Form 7004 for an S corporation, extends the time to file, not the time to pay.
- Most CP2000 notices ask for a response within 30 days of the notice date. More time can sometimes be requested by phone.
- Clients should not email Social Security numbers, bank account numbers, or tax documents. Uploads go through the secure portal.

## Workflow 1: Individual return each season

The ideal individual return starts with an inquiry or the January invitation, a fit decision, and a signed engagement letter. The client completes the organizer and uploads documents, with reminders while documents are missing. If documents are still missing close to the deadline, the preparer files an extension and tells the client what to pay by the April deadline. The preparer prepares and reviews the return and enters the exact fee. The client reviews the return and pays, then signs Form 8879. The preparer transmits the return, records acceptance or rejection, and delivers the copy. After filing, follow-ups keep the client in touch until next season.

1. **Inquiry.** A new client submits the inquiry form and describes the situation. The reply email gives the fee range and says the exact fee is confirmed before payment. It also asks the client never to email a Social Security number, bank account number, or tax document, and to upload them in the secure portal only. The inquiry alerts the client coordinator.
2. **Fit.** The practice decides whether to accept the client, based on capacity and fit. If the practice cannot take the return this season, a polite decline tells the client not to wait and points them to the IRS directory of credentialed preparers.
3. **Season start.** For an accepted new client, or on a set January date such as January 10 for returning clients, the season starts. The client receives this year's engagement letter, the organizer link, and the three steps for the season: sign the engagement letter, fill in the organizer and upload documents, and review and sign the return. The tax year folders are created, and the document reminders start.
4. **Engagement letter.** The client signs the individual engagement letter. It says the practice prepares the federal return and the state return of residence from the information the client gives, does not audit or verify that information, and will ask about anything that looks incomplete or inconsistent. It says the client gives complete and accurate information, keeps supporting records, reviews the return before signing, and is responsible for what the return says. It states the fee approach, that the return is filed only after Form 8879 is signed, the extension terms, the privacy commitment, and how long records are kept. When the letter is signed, convert a new prospect to a Client if they are not one already, so later invoices and portal documents reach them.
5. **Organizer and uploads.** The client fills in the organizer and uploads tax forms such as W-2s and 1099s. When the documents are in, the client is thanked and told the practice will ask if anything is missing.
6. **Document reminders.** While documents are still missing, reminders go out asking the client to upload what they have and say what is coming. Record the filing deadline in a date field so the reminders and the extension check line up with it.
7. **Extension.** If documents are not all in by a set date before the deadline, for example April 1, the client is told an extension will be filed, which gives more time to file, until October, but not more time to pay. The preparer estimates any tax due and tells the client what to pay by the April deadline. Filing the extension is the preparer's judgment and act. When it is filed, the client is told and asked to upload the rest of the documents.
8. **Preparation and review.** When the documents are in, the preparer prepares and reviews the return, asks about anything incomplete or inconsistent, completes Form 8867 where it applies, and enters the exact fee.
9. **Review and payment.** The client is told the return is ready in the review folder, asked to read it carefully, and given the fee and the invoice. The invoice reads the fee the preparer entered. Payment is due before filing. When the fee is paid, the preparer is alerted.
10. **E-file signature.** After payment, the client is asked to sign Form 8879, which is sent from the tax software, and to sign it only after reviewing the return.
11. **Filing.** When the form is signed, the preparer transmits the return in the tax software. If the IRS accepts it, the client is told, and the copy and acceptance notice are placed in the portal, with where to pay or track a refund. If the IRS rejects it, the client is told it is usually a correction the practice can fix, and the preparer follows up if anything is needed from the client.
12. **After filing.** Follow-ups after filing mention quarterly estimated payments if the client owed or income changed, and ask the client to report life changes such as a new job, a move, a baby, or a new business before next season.
13. **Next season.** The January invitation starts the next season for returning clients. A schedule sends each step once, so reset seasonal reminder schedules by removing and adding the client again after the new deadline is set, so reminders that already went out can send again.

## Workflow 2: S corporation return each year

The ideal S corporation return starts in January with the engagement letter and a deposit, collects the books and documents, and branches to an extension if the books are not in by March 1. The preparer prepares the return and the K-1s, an officer signs the e-file authorization, the return is filed, the K-1s are delivered for the shareholders, and the balance is billed on acceptance.

1. **Inquiry.** A business owner asks about an S corporation return. The reply gives the fee approach, the March 15 deadline, and the extension rule, and asks for uploads in the secure portal only.
2. **Fit.** The practice accepts or declines based on capacity and fit. A decline tells the owner to look for a preparer soon, because the return is due March 15.
3. **Account setup.** The S corporation is set up as a Company, with the officer as the Primary Contact who acts for the company. The practice represents the corporation, not its shareholders personally.
4. **Year start.** For an accepted new client, or on a set January date such as January 5 for existing clients, the engagement letter goes out with the link to upload the year-end books, and the year folders are created.
5. **Engagement letter.** An officer signs the S corporation engagement letter. It says the practice prepares Form 1120-S, the state return, and a Schedule K-1 for each shareholder from the books and information provided, does not audit the books, and quotes first if the books must be adjusted or reconciled. It states the fee, the deposit, the March 15 deadline, the extension if the books are not complete by March 1, that shareholders may need to extend their own returns until they have their K-1s, the officer signature on the e-file authorization, and how long records are kept.
6. **Deposit.** When the engagement letter is signed, the deposit invoice, for example half the fee, goes out. The balance is billed on acceptance.
7. **Books.** The client uploads the year-end books. Reminders go out while the books are missing. When the books arrive, the preparer is alerted.
8. **Extension.** If the books are not in by March 1, the client is told an extension will be filed by March 15, and asked to tell each shareholder that the K-1 will come later and that they may need to extend their own returns. The preparer files Form 7004. When the extension is filed, the client is told the new deadline, September 15, and asked to upload the books when ready.
9. **Preparation.** The preparer prepares and reviews the return and the K-1s.
10. **Signature and filing.** The return and each shareholder's K-1 are placed in the return and K-1s folder for review, and the e-file signature form is sent from the tax software for an officer to sign. The preparer transmits the return and records acceptance.
11. **Delivery and balance.** When the return is accepted, the client is asked to send each shareholder their K-1 from the folder, and the balance invoice is placed in the portal. The preparer adds any extra K-1 charges to the balance invoice. When the balance is paid, the coordinator is alerted.

## Workflow 3: IRS notice help

The ideal notice engagement starts with a secure upload of the notice, a decision on whether the practice can help, and a signed review engagement with a review fee. The preparer reads the notice and the return, reports findings, and quotes any response. Where representation is needed, the power of attorney is filed. The response is sent, follow-ups watch for the IRS reply, and the engagement closes when the IRS letter shows it is resolved.

1. **Notice upload.** The client uploads the notice through a notice upload form and enters the notice number and date. The confirmation says not to ignore the notice, because most must be answered by the date printed on them, often 30 days from the notice date. It explains the review and says any response is quoted before work starts. The preparer is alerted, and the practice replies within one business day.
2. **Deadline recorded.** Record the notice date and the response deadline from the notice itself. Deadline alerts set for 10 days before a 30-day deadline, and on the 30-day deadline, assume the common 30-day notice, so the preparer checks the actual date on each notice.
3. **Decision.** The preparer decides whether the practice can help. If the notice needs help the practice does not offer, such as a tax attorney for a court matter, the decline says so, tells the client not to miss the date on the notice, and mentions the Taxpayer Advocate Service.
4. **Review engagement.** The client signs the notice review engagement letter and pays the review fee. The letter names the notice and its date, says the practice does not contact the IRS for the client until the client signs an IRS power of attorney, Form 2848, and says the date on the notice matters most. If the review cannot finish by then, the practice asks the IRS for more time where the notice allows it, and some deadlines cannot be extended.
5. **Review.** When the review fee is paid, the client is told the review is under way and when to expect findings, for example within three business days. The preparer reads the notice and the return.
6. **Findings and response quote.** The findings are placed in the portal. If a response is needed, the client is given the quoted response fee and the invoice, and work starts when it is paid.
7. **Authority.** If the practice will contact the IRS for the client, the representative files Form 2848. When the power of attorney is on file, the client is told the IRS will talk to the practice about the notice, and asked to upload any other letter right away.
8. **Response.** The preparer prepares and sends the response and records it. The client is told it was sent, that replies often take 60 days or more, and to upload any letter received.
9. **Follow-up.** After the response, follow-ups remind the preparer to check for the IRS reply.
10. **Resolved.** When the IRS letter shows the notice is closed, the preparer records it. The client is told, the final letter is placed in the portal, and the client is asked to keep it with their tax records.

## Gates and constraints

- Confirm the exact fee before payment, and collect payment before filing, unless the practice agrees other terms.
- Do not file a return until the e-file signature authorization is signed.
- An extension gives more time to file, not more time to pay. Tell the client what to pay by the original deadline.
- Keep tax documents, Social Security numbers, and bank details out of email. Use the secure portal uploads.
- Do not use or disclose return information for anything other than preparing the return without the taxpayer's separate written consent.
- Do not contact the IRS for a client on a notice until the power of attorney is on file.
- Check the actual response date printed on each notice before relying on a 30-day alert.
- Reset seasonal schedules by removing and adding the client again after the new deadline is set.

## Configuration notes

- Form 8879 and the business e-file authorization come from the tax software. Transmission and acceptance are recorded from the tax software by the preparer.
- The fee invoice for an individual return reads the fee the preparer enters. Extra K-1 charges on the S corporation balance invoice are added by the preparer.
- Filing deadlines differ by return, for example April 15 for many individual returns and March 15 for S corporation returns. Store each client's deadline in a date field.
- For business returns, the Company holds the engagement, and the officer signs as the Primary Contact.
- Sample fees in the research are examples, not a pricing recommendation.
- State notice rules and state deadlines were not covered in the research. Check them for the practice's states.

## What stays with a person

- Deciding whether to accept a client or a notice.
- Reviewing documents, preparing and reviewing returns, and due diligence questions.
- Entering the exact fee and quoting a notice response.
- Filing extensions, transmitting returns, and filing Form 2848.
- Reading IRS replies and deciding when a notice is resolved.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
- Related: [niche chain 01, Accounting / CPA](niche-01-accounting-cpa.md), [niche chain 06, Bookkeeping](niche-06-bookkeeping.md)
