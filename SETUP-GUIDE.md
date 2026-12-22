# NeedNow Vadodara: Website ko live karne ka guide

Aapko coding nahi karni. Bas neeche ke steps copy-paste karne hain. Total time: lagbhag 30-40 minute. Sab kuch free hai.

## Pehle test karo (2 minute)
1. `index.html` file par double-click karo. Browser mein khul jayegi.
2. Upar "Test mode" ka peela banner dikhega. "Add sample items" dabao.
3. Listing banao, sign in karo (naam + mobile), request bhejo.
4. Sign out karke dusre naam/number se sign in karo aur request accept karke dekho. Poora flow test ho jata hai.

Test mode mein data sirf aapke computer mein save hota hai. Public ke liye neeche ke steps karo.

## Step 1: Firebase project banao (free)
1. https://console.firebase.google.com par Google account se login karo.
2. **Create a project** dabao. Naam: `neednow-vadodara`. Google Analytics band kar do. **Create**.
3. Left menu mein **Build > Authentication > Get started**. **Google** ko enable karo, apna email support email choose karo, **Save**.
4. Left menu mein **Build > Firestore Database > Create database**. Location: `asia-south1 (Mumbai)`. **Production mode** chuno, **Create**.
5. Firestore ke upar **Rules** tab kholo. Pura purana text delete karke ye paste karo, phir **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAdmin() {
      return request.auth != null
        && request.auth.token.email == 'YOUR_ADMIN_EMAIL'
        && request.auth.token.email_verified == true;
    }

    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }

    match /listings/{id} {
      allow read: if true;
      allow create: if request.auth != null && request.resource.data.ownerId == request.auth.uid;
      allow update, delete: if request.auth != null && resource.data.ownerId == request.auth.uid;
    }

    match /requests/{id} {
      allow create: if request.auth != null
        && request.resource.data.borrowerId == request.auth.uid
        && request.resource.data.ownerId != request.auth.uid
        && request.resource.data.status == 'pending'
        && request.resource.data.feeStatus == 'unpaid'
        && request.resource.data.days is int
        && request.resource.data.days >= 1 && request.resource.data.days <= 7
        && request.resource.data.rent == get(/databases/$(database)/documents/listings/$(request.resource.data.listingId)).data.price * request.resource.data.days
        && request.resource.data.deposit == get(/databases/$(database)/documents/listings/$(request.resource.data.listingId)).data.deposit
        && request.resource.data.fee >= 0 && request.resource.data.fee <= 500
        && request.resource.data.total == request.resource.data.rent + request.resource.data.deposit + request.resource.data.fee
        && get(/databases/$(database)/documents/listings/$(request.resource.data.listingId)).data.ownerId == request.resource.data.ownerId;

      allow read: if request.auth != null
        && (resource.data.borrowerId == request.auth.uid || resource.data.ownerId == request.auth.uid || isAdmin());

      allow update: if request.auth != null && (
        // owner: status, payout UPI, damage claim. Never money fields.
        (resource.data.ownerId == request.auth.uid
          && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['feeStatus','utr','fee','paidAt','rent','deposit','total','days','refundUpi','deduct','refundDone','refundRef','refundAt','ownerPaid','ownerRef','ownerPaidAt','dispute','disputeNote']))
        ||
        // borrower: submit payment proof and refund UPI only
        (resource.data.borrowerId == request.auth.uid
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['feeStatus','utr','refundUpi'])
          && request.resource.data.feeStatus == 'submitted'
          && resource.data.status == 'accepted'
          && resource.data.feeStatus in ['unpaid','rejected'])
        ||
        // either side: report a problem
        ((resource.data.ownerId == request.auth.uid || resource.data.borrowerId == request.auth.uid)
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['dispute','disputeNote'])
          && request.resource.data.dispute == true
          && request.resource.data.disputeNote is string
          && request.resource.data.disputeNote.size() <= 300)
        ||
        isAdmin()
      );

      match /messages/{mid} {
        allow read: if request.auth != null
          && get(/databases/$(database)/documents/requests/$(id)).data.feeStatus == 'paid'
          && get(/databases/$(database)/documents/requests/$(id)).data.status == 'accepted'
          && (get(/databases/$(database)/documents/requests/$(id)).data.ownerId == request.auth.uid
              || get(/databases/$(database)/documents/requests/$(id)).data.borrowerId == request.auth.uid);
        allow create: if request.auth != null
          && request.resource.data.fromId == request.auth.uid
          && request.resource.data.keys().hasOnly(['fromId','fromName','text','createdAt'])
          && request.resource.data.text is string
          && request.resource.data.text.size() > 0
          && request.resource.data.text.size() <= 500
          && get(/databases/$(database)/documents/requests/$(id)).data.feeStatus == 'paid'
          && get(/databases/$(database)/documents/requests/$(id)).data.status == 'accepted'
          && (get(/databases/$(database)/documents/requests/$(id)).data.ownerId == request.auth.uid
              || get(/databases/$(database)/documents/requests/$(id)).data.borrowerId == request.auth.uid);
        allow update, delete: if false;
      }
    }

    match /reviews/{id} {
      allow read: if true;
      allow create: if request.auth != null
        && request.resource.data.fromId == request.auth.uid
        && id == request.resource.data.requestId + '_' + request.auth.uid
        && request.resource.data.stars is int
        && request.resource.data.stars >= 1 && request.resource.data.stars <= 5
        && (!('comment' in request.resource.data) || request.resource.data.comment.size() <= 200)
        && get(/databases/$(database)/documents/requests/$(request.resource.data.requestId)).data.status == 'returned'
        && (
          (get(/databases/$(database)/documents/requests/$(request.resource.data.requestId)).data.ownerId == request.auth.uid
            && get(/databases/$(database)/documents/requests/$(request.resource.data.requestId)).data.borrowerId == request.resource.data.toId
            && request.resource.data.subject == 'borrower')
          ||
          (get(/databases/$(database)/documents/requests/$(request.resource.data.requestId)).data.borrowerId == request.auth.uid
            && get(/databases/$(database)/documents/requests/$(request.resource.data.requestId)).data.ownerId == request.resource.data.toId
            && request.resource.data.subject == 'lender')
        );
      allow update, delete: if false;
    }
  }
}
```

**Dhyan:** Is code mein admin email `YOUR_ADMIN_EMAIL` pehle se likha hai. Agar aap alag email use karte ho to wo badal lena. Phir **Publish** dabao.


## Step 2: Config copy karke index.html mein daalo
1. Firebase mein upar **Project settings** (gear icon) kholo.
2. Neeche **Your apps** mein `</>` (Web) icon dabao. App nickname: `neednow-web`. **Register app**.
3. Jo `firebaseConfig = { ... }` dikhe, uske andar ka hissa copy karo.
4. `index.html` ko Notepad mein kholo (right click > Open with > Notepad). `const FIREBASE_CONFIG = null;` wali line dhundo.
5. Usse aise badal do (apni values ke saath):

```
const FIREBASE_CONFIG = { apiKey:"...", authDomain:"...", projectId:"...", storageBucket:"...", messagingSenderId:"...", appId:"..." };
```
6. File **Save** karo.

## Step 3: Website ko internet par daalo (free)
1. https://app.netlify.com/drop kholo (free account banao).
2. Pura `neednow-vadodara` folder us page par drag-and-drop karo.
3. Aapko ek link milega, jaise `random-name.netlify.app`. Site settings mein jaake naam badal sakte ho (`neednow-vadodara.netlify.app`).

## Step 4: Google login ko allow karo
1. Firebase > Authentication > **Settings > Authorized domains > Add domain**.
2. Apna Netlify domain (jaise `neednow-vadodara.netlify.app`) add karo.

Ab website live hai. Link kisi ko bhi bhejo, Vadodara ka koi bhi use kar sakta hai.

## Checkout aur paise ka flow (deposit aapke paas rehta hai)
1. Borrower din chunta hai (1 se 7). Request ke time hi dikh jata hai: **Rent + Refundable deposit + Platform fee = Total**. Is waqt kuch pay nahi karna.
2. Owner Accept karta hai (is waqt UPI ya paisa kuch nahi maanga jata).
3. Borrower ko **Checkout** dikhta hai. Wo **poora Total sirf aapki (NeedNow ki) UPI ID par** bhejta hai, owner ko seedha kuch nahi, apni **refund UPI ID** deta hai, aur 12-digit transaction ID daalta hai.
4. Aap **Admin > 1. Verify payments** mein apne UPI app mein dekhte ho ki **poora Total** aaya, phir **Mark paid** dabate ho. Chat khul jata hai.
5. Item lautne par owner **Mark returned** dabata hai aur apni **UPI ID** deta hai (taaki aap use uska rent bhej sako). Agar item kharab/late tha to "Returned in good condition" ka tick hata deta hai (admin ko flag dikhta hai).
6. **Admin > 2. Settle returned items** mein:
   - Zarurat ho to **Deduct from deposit** se damage ka paisa owner ke liye kaato.
   - Borrower ko deposit wapas bhejo: **Pay via UPI app** dabao (amount pehle se bhara aata hai), payment karo, phir **Mark sent**.
   - Owner ko rent bhejo: wahi tareeka, phir **Mark sent**.
7. **Platform fee** aapki rehti hai. Baaki paisa sirf "users ka" hai (Admin ke upar "Held for users" mein dikhta hai).
8. Agar owner return confirm karna bhool jaye, to **Admin > 3. Active rentals** mein aap khud "Mark returned (admin)" kar sakte ho. Koi bhi user **Report problem** dabaye to Admin mein laal flag dikhta hai, us request ka paisa tab tak mat bhejna jab tak maamla suljha na lo.

**Zaruri savdhaniyan:**
- Users ka paisa aapke paas rehta hai. **Ise apne kharche mein mat milana.** Iske liye alag bank account/UPI rakhna behtar hai.
- Har payout ka record rakho (website mein ref/UTR save hota hai).
- Public launch se pehle ek **CA aur lawyer** se zaroor poochho: doosron ka paisa rakhna aur wapas karna RBI ke Payment Aggregator/escrow niyamon ke daayre mein aa sakta hai. College pilot mein chhote amounts aur jaan-pehchan ke logon ke saath chala sakte ho, par bade paimane ke liye Razorpay Route ya Cashfree jaise licensed marketplace payments chahiye.
- Terms & Conditions mein likho ki deposit kab wapas hoga (jaise return confirm hone ke 24 ghante mein).
- Platform fee ek kamayi hai, uspar tax lagega (CA se poochho).

## Chat kaise kaam karta hai
- **Booking khatam hote hi (owner Mark returned dabaye) chat band ho jati hai** aur dobara nahi khulti. Rules bhi message bhejna aur padhna dono rok dete hain.
- Fee verify hone ke baad "My activity" mein **Chat** button aata hai. Message real-time aate hain.
- Naya message aane par Chat button par **(new)** dikhta hai, "My activity" par number badge aata hai, aur browser tab ke title mein bhi (1) dikhta hai.
- Agar koi chat mein 10-digit phone number likhta hai, to warning aati hai ki deal NeedNow ke bahar jaayegi to rating aur protection nahi milega.
- **Limit:** Phone par push notification nahi aata. Message tabhi dikhta hai jab site khuli ho. Isliye meetup se pehle users ko site kholni padegi. Push notification Phase 2 mein add ho sakta hai.

## Profile aur rating kaise kaam karta hai
- Jab owner "Mark returned" dabata hai, use borrower ko star rating deni padti hai (aur batana padta hai ki cheez time par aayi aur sahi haalat mein aayi). Ye rating borrower ke **record** mein judti hai.
- Borrower bhi owner ko rate kar sakta hai (optional).
- **Trust score** = 60% star ratings + 20% on-time returns + 20% item ki condition. Naye logon ka score 4.0 ke aas-paas shuru hota hai.
- Levels: New member, Rising borrower, Trusted borrower (3+ borrows, 4.0+), Super borrower (10+ borrows, 4.5+).
- Owner ko request par borrower ki rating dikhti hai, to Accept/Decline karna aasan hota hai.

## Live hone ke baad kya karna hai
- Pehle 20-30 items khud ya dosto se daalwao, warna website khaali dikhegi.
- Link WhatsApp groups, hostels aur college clubs mein share karo.
- Judges ko dikhane ke liye live site kholo aur real listing + request dikhao.

## Abhi ke limits (judges puche to ye bolna)
- Rating system mein do dost milkar ek-dusre ko fake ratings de sakte hain. Isko rokne ke liye Phase 2 mein deposit/payment se record jodna padega.
- Payment, deposit wallet aur ID verification abhi website mein nahi hain. Abhi trust Google login + phone number + public meetup par chalta hai. Ye next phase ka plan hai.
- Photos upload abhi nahi hai.
- Notifications nahi hain. Owner ko "My activity" kholni padti hai (badge dikhta hai).
- Koi problem aaye to error ka screenshot mujhe bhejo, main fix kar dunga.
