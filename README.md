# Simple In-between Blogpost Content Locker

A lightweight JavaScript + CSS content locker for blogposts written in Google's Blogging Site, Blogger.com.  
It allows you to protect specific sections or paragraphs with a password,  
limit login attempts, and enforce a timed lockout using cookies.

## Features
- Password-protected content (front-end only)
- Attempt limit (default: 3 tries)
- Lockout timer (default: 10 seconds)
- Cookie-based session persistence
- Logout option
- Dark mode support

## Usage
1. Add the HTML structure to your blogpost, and switch to "HTML View".
2. Customize the password in `checkPassword()` function.
3. Adjust `maxAttempts` and `lockoutTime` as needed.
4. Place your protected content inside the `#protected-content` div.

## Notes
- This is a **front-end only** solution — not secure for sensitive data, DO NOT USE THIS AS A PASSWORD LOCKER.
- Best used for casual gating (e.g., bonus tips, hidden paragraphs).
- See the string "if (password === "A123@#")" default password is A123@#
