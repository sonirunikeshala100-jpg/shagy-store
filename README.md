# SHAGY STORE — Website Setup (GitHub Pages + Firebase)

මෙම website එක SHAGY STORE Firebase project එක (`shagy-store`) භාවිතා කරයි.

## Website එකේ තියෙන දේවල්
- Customerලාට products/posts බලන්න පුළුවන්.
- Category filter: Android Optimize, iOS Optimize, FF Accounts.
- හැම product එකකටම photo URL, description, price (LKR) දාන්න පුළුවන්.
- BUY NOW button එකෙන් product details සහ price එක WhatsApp order message එකකට යනවා.
- Admin email/password login.
- Adminට Add / Edit / Delete products.
- Admin access එක Firestore `admins/{UID}` document එකේ `active: true` තිබෙන account එකට පමණයි.

## 1. Firebase Web App Config එක දාන්න
1. https://console.firebase.google.com/ open කරන්න.
2. `SHAGY STORE` project එක (`shagy-store`) තෝරන්න.
3. ⚙️ Project settings → General → Your apps → Web app යන්න.
4. SDK setup and configuration → Config තෝරන්න.
5. ඔයාගේ screenshot එකේ තිබුණු Web App Config එක `index.html` තුළ දැනටමත් ඇතුළත් කර ඇත.
6. Website එක publish කිරීමට පෙර Firebase Authentication, Firestore Database සහ Admin UID setup පියවර පහත පරිදි පරීක්ෂා කරන්න.

Firebase Web config එකේ API key එක website එකේ තිබීම සාමාන්‍යයි. ආරක්ෂාව Firestore Rules සහ Admin UID check එකෙන් ලැබේ. Email/password කිසිවිටෙක code එකට දාන්න එපා.

## 2. Admin account එක පරීක්ෂා කරන්න
පෙර setup එකේ Email/Password Authentication enable කර Admin user එක create කර තිබුණා.
- Authentication → Users තුළ admin user එක තිබෙන බව බලන්න.
- ඒ userගේ UID එක copy කරන්න.
- Firestore Database → Data තුළ `admins` collection එකේ Document ID එක UID එක විය යුතුයි.
- එහි `active` field එක Boolean `true` විය යුතුයි.

## 3. Firestore Rules
Firebase Console → Firestore Database → Rules තුළ පහත rules publish කරන්න. මේ rules වලින් products public read පමණයි; create/edit/delete කරන්න පුළුවන් active admin කෙනෙකුට පමණයි.

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null
        && exists(/databases/$(database)/documents/admins/$(request.auth.uid))
        && get(/databases/$(database)/documents/admins/$(request.auth.uid)).data.active == true;
    }
    match /admins/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }
    match /products/{productId} {
      allow read: if true;
      allow create, update, delete: if isAdmin();
    }
  }
}
```

## 4. GitHub Pages වෙත දාන්න
1. ZIP file එක Extract කරන්න.
2. ඇතුළත `SHAGY_STORE` folder එකේ files හතරම GitHub repository එකේ root එකට upload කරන්න: `index.html`, `firebase.json`, `.firebaserc`, `firestore.rules` (සහ අවශ්‍ය නම් README).
3. GitHub repository → Settings → Pages → Deploy from a branch → `main` සහ `/(root)` → Save.
4. GitHub Pages link එක open කරන්න.

## 5. Product එකක් දාන්නේ කොහොමද?
1. Website එකේ Admin Login click කරන්න.
2. Firebase Authentication තුළ create කළ admin email/password ඇතුළත් කරන්න.
3. Add Product click කරන්න.
4. Product name, category, description, price සහ image HTTPS URL එක දාන්න.
5. Publish Product click කරන්න.

**Image note:** මේ version එකේ product photo එකකට direct HTTPS image URL එකක් යොදනවා. File upload feature එකක් නැහැ. Image එක public image hosting එකකින් HTTPS link එකක් ලබාගෙන දාන්න.

## WhatsApp number
දැනට order number එක `94704102942` (0704102942) ලෙස set කර ඇත. වෙනස් කිරීමට `index.html` තුළ `94704102942` සොයලා වෙනස් කරන්න.
