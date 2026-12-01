# GymBill (prototype)

Gym billing app in a single file. Double-click `index.html` to open it; no install or server.

- Fake sample data, saved in this browser only. Settings → Reset demo data restores it.
- The role switcher is a demo, not real sign-in. Do not enter real member data.
- Self-tests: sign in, then open Settings → Run self-tests (or `index.html#/__tests` once signed in).
- Sign-in is simulated: any email and password work (even blank), and you land on the Admin dashboard. The values are not checked or saved. Never type a real password. You stay signed in after reloading until you choose Sign out.
- Roles (top-right menu): Admin, Front desk, Viewer and Subscriber. As Subscriber, pick a member to see only their invoices.
- Pay now is a simulated checkout: no card details are collected and no money moves.
- Switching roles is not security. Anyone using the app can switch roles and see all its data; real privacy and payments need a backend (Level 3).
- Opened an earlier version before? Your saved data is kept, and unchanged sample members are renamed to Somali names when you reload. Reset demo data (Admin) replaces everything with fresh sample data.
