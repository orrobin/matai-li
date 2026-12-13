# מתאים לי · landing page

Static landing page for the job-matcher demand test. Sign-ups go to the Supabase table `jm_signups` (insert-only for visitors).
Source of truth: `demand-test/landing.html` in the private repo `orrobin/job-matcher`. Copy it here as `index.html` after changes.

Deploy: import this repo in Vercel (Framework preset: Other, no build command). Add `?src=<group>` to links to count sign-ups per post.
