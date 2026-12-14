# Website admin: Supabase setup guide

The admin page is hidden. Open it by adding `#admin` to the website address:

    https://your-site.netlify.app/#admin

There is no link to it on the site. The login page asks for a **password only**.

Until Supabase is connected, the admin opens in **demo mode** (changes are saved only in that browser). Do the steps below once and every save goes live for all visitors. The Supabase **free plan** is enough, including photo storage.

---

## 1. Create the project

1. Go to https://supabase.com → **Start your project** → sign in (ideally with the client's Google account, crescentshariff@gmail.com).
2. **New project** → name `noorulla-shariff-site`, set a database password (save it somewhere), region **South Asia (Mumbai)** → Create. Wait about 2 minutes.

## 2. Create the admin user (this is where the login password is set)

1. Left menu → **Authentication → Users** → **Add user → Create new user**.
2. Email: `crescentshariff@gmail.com`, Password: the password the client will type on the admin page.
3. Tick **Auto Confirm User** → Create user.
4. **Authentication → Sign In / Providers** (or **Settings**) → turn **off** "Allow new users to sign up" → Save. Then nobody else can create an account.

## 3. Create the database table and photo storage

Left menu → **SQL Editor** → **New query** → paste everything below → **Run**:

```sql
-- Website content (one row holds the whole site)
create table if not exists public.site (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz default now()
);
alter table public.site enable row level security;

create policy "Anyone can read the site"
  on public.site for select using (true);

create policy "Only the admin can change the site"
  on public.site for all to authenticated
  using ((auth.jwt() ->> 'email') = 'crescentshariff@gmail.com')
  with check ((auth.jwt() ->> 'email') = 'crescentshariff@gmail.com');

-- Public photo storage
insert into storage.buckets (id, name, public)
values ('media', 'media', true)
on conflict (id) do nothing;

create policy "Anyone can view photos"
  on storage.objects for select using (bucket_id = 'media');

create policy "Only the admin can upload photos"
  on storage.objects for insert to authenticated
  with check (bucket_id = 'media' and (auth.jwt() ->> 'email') = 'crescentshariff@gmail.com');

create policy "Only the admin can replace photos"
  on storage.objects for update to authenticated
  using (bucket_id = 'media' and (auth.jwt() ->> 'email') = 'crescentshariff@gmail.com');

create policy "Only the admin can delete photos"
  on storage.objects for delete to authenticated
  using (bucket_id = 'media' and (auth.jwt() ->> 'email') = 'crescentshariff@gmail.com');
```

You should see "Success. No rows returned".

If you use a different admin email, change `crescentshariff@gmail.com` in **all** the lines above and in step 4.

## 4. Put the two keys into the website

1. Left menu → **Project Settings → API** (or **Connect**, or **API Keys**).
2. Copy the **Project URL** (looks like `https://abcdxyz.supabase.co`).
3. Copy the **anon public** key (or the **publishable** key `sb_publishable_...`). Do **not** use the `service_role` / secret key.
4. Open `index.html`, find this line near the start of the script:

```js
const SUPABASE={url:'',anonKey:'',adminEmail:'crescentshariff@gmail.com'};
```

and fill it in:

```js
const SUPABASE={url:'https://abcdxyz.supabase.co',anonKey:'eyJhbGciOi...',adminEmail:'crescentshariff@gmail.com'};
```

The anon/publishable key is safe in a website. The security rules from step 3 decide who can change things.

## 5. Upload to Netlify

Upload `index.html` and `portrait.jpg` together (drag the folder onto https://app.netlify.com/drop, or redeploy).

## 6. First login

1. Open `https://your-site/#admin` → type the password → **Log in**.
2. Change anything → **Save & publish**. The first save copies all current content into Supabase; from then on the site loads from there.

---

## What the client can edit

| Tab | What it changes |
|---|---|
| Home & General | Name (English/Tamil), tagline, introduction, proverb, **author photo**, featured book |
| Biography | Biography in both languages, key facts |
| Books | Add / edit / delete / reorder: title, category, price, year, description, **cover photo** |
| Products | Same as books |
| Awards, News & Events, Anthologies, Interviews | Add / edit / delete entries |
| Chrestomathy | Selected passages |
| Service | Numbers (50+, 25+…) and roles |
| Pictures | **Upload photos** with captions |
| Contact & Rights | Address, email, phones, WhatsApp order number, Facebook, Instagram, blog address, rights text |

## Good to know

- **Change the password:** Supabase → Authentication → Users → click the user → reset/update password.
- **Free-plan pause:** Supabase pauses free projects after about a week with no activity at all. Visitors opening the site count as activity, so a site with regular visitors stays awake. If it ever pauses, the site still shows its built-in content; press **Restore** in the Supabase dashboard.
- Each field has an English box and a Tamil box. If the Tamil box is empty, the English text shows in Tamil mode.
- Photos are resized automatically before upload.
- A login lasts one hour. If it expires while editing, log in again and press Save. Edits are not lost.
