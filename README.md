# TrueSpare app setup (free)

Files: `index.html` (the whole app), `config.js` (your two Supabase keys), `manifest.webmanifest`, `sw.js`, `icons/`, `supabase/schema.sql` (database).

## 1. Supabase project (5 min)
1. supabase.com -> New project (free plan). Choose a region near India (Mumbai / Singapore).
2. **Authentication -> Providers -> Email**: switch **Confirm email OFF**. (Login uses phone number + 6-digit PIN behind the scenes, so no SMS cost.)
3. **SQL Editor -> New query**: paste all of `supabase/schema.sql` -> Run. You can run it again any time.
4. **Project Settings -> API**: copy *Project URL* and the *anon public* key into `config.js`.
   Never put the `service_role` key anywhere in this folder.

## 2. Make yourself the shop owner
1. Open the app (step 3), tap Sign in -> Create account with **9100216047** and a PIN.
2. In Supabase SQL Editor run:
   `update public.profiles set is_admin = true, approved = true where phone = '9100216047';`
3. Reload the app. You now see **Shop** and **Orders** buttons.

## 3. Put the app online (free)
Option A, GitHub Pages: new repo, upload these files (not `initial_parts.csv`), Settings -> Pages -> Deploy from branch -> main / root. Link: `https://<user>.github.io/<repo>/`.
Option B, Netlify: drag this folder into app.netlify.com/drop.
On a phone, open the link in Chrome -> menu -> Add to Home screen.

## 4. Load your stock
Shop -> Update stock -> choose `initial_parts.csv` (or save your Inventory sheet as CSV) -> Read file -> Apply.
`initial_parts.csv` contains supplier discounts. Keep it private, do not upload it to GitHub.

## How it works
- Prices are calculated on the server when an order is placed, so nobody can change a price from the browser. Supplier discount is never sent to customers, only the discount level.
- Customer 3%. Mechanic 10% (Honda 8%) after you approve them in Shop -> Mechanics. Regular (4 accepted orders or Rs 15,000 in 30 days) +2%. Regular plus bulk (Rs 10,000 MRP or 20 items) +2% more (Honda +1%).
- Stock reduces when you press **Accept order**. If you cancel an accepted order the stock comes back.
- Orders refresh about every 20 seconds while the app is open.

## Forgot PIN
Supabase -> Authentication -> Users -> the user (`<number>@users.truespare.app`) -> Send/Update password. The password is `ts` followed by the 6-digit PIN, for example PIN 123456 = `ts123456`.

## Free plan notes
Supabase free projects pause after 7 days with no activity. Opening the app or the Supabase dashboard wakes it up. Take a backup now and then (Table Editor -> export CSV).
