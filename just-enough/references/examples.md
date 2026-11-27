# Before and after

## A status reply (too much)

Before:
> Great question! I've gone ahead and taken a look at the issue you mentioned. After carefully reviewing the code, I discovered that the problem was related to how dates were being parsed. It's worth noting that this is a common issue. I've implemented a robust fix that should seamlessly resolve it. Let me know if you have any other questions!

After:
> Fixed. Dates typed as 27/11 were read as month 27, so the invoice list skipped them. They're read day-first now, and a test covers it.

## A status reply (too little)

Before:
> done. K1 ok, 534 cut, gates green → push?

After:
> Sales can no longer read invoice numbers, and every test passed. Should I push it to the test site?

## A decision

Before:
> There are several options to consider here, each with its own pros and cons. Option A offers flexibility, while option B provides simplicity. Ultimately, the best choice depends on your specific needs and priorities.

After:
> Use option B. It's one setting instead of a new service, and it covers everything you asked for. The cost: you can't schedule exports later without switching to A.

## An email asking for something

Before:
> I hope this email finds you well. I wanted to reach out regarding the project we discussed. It would be greatly appreciated if you could possibly send over the relevant documents at your earliest convenience.

After:
> Hi Sara, could you send the signed contract and the floor plans by Thursday? We need them to book the site visit.

## A commit message

Before:
> feat: implemented robust and seamless enhancements to the payment flow, significantly improving UX

After:
> payments: name the person being paid on every voucher. Commission orders showed a blank payee when the rep had no name at filing time; the name is read live now.

## An error on a screen

Before:
> «عذراً، لقد حدث خطأ ما أثناء محاولة القيام بعملية حفظ البيانات. يرجى المحاولة مرة أخرى لاحقاً.»

After:
> «تعذّر الحفظ: انقطع الاتصال. أعد المحاولة.»

## A landing page line

Before:
> «في عالمنا المتسارع، نقدم لك حلولاً مبتكرة ومتكاملة تُحدث نقلة نوعية في رحلة إدارة أعمالك.»

After:
> «نظام واحد للمبيعات والمالية والمشاريع. ترى كل صفقة من الحجز حتى التحصيل.»

## A message to an employee

Before:
> «عزيزي عمر، نود إعلامك بأنه قد تمت الموافقة على طلبك بنجاح، وسيتم تحويل المبلغ إلى حسابك في أقرب وقت ممكن. نتمنى لك يوماً سعيداً!»

After:
> «هلا عمر، اعتمدنا طلبك، والمبلغ يوصلك بكرة إن شاء الله.»

## A line the page already says

Before:
> «0 ريال شهرياً. بلا اشتراك ولا رسوم تأسيس. تدفع عن كل عملية فقط.» (with the fee table right below it)

After:
> «0 ريال شهرياً. بلا اشتراك ولا رسوم تأسيس.»

The fee table already shows that you pay per transaction. Saying it again in words adds length, not meaning.
