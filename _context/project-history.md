# Project history (exported from the claude.ai "Srishti" project, 23 Nov 2026)

Background only. The rules that matter are in `/CLAUDE.md`.

## Chat 1 — "Friend's site on Vercel" (13 Nov 2026)
- Confirmed one Vercel account can host this site alongside pratikrenuse.com and the 100 Days project. Usage limits are shared across the account.
- Flag: Vercel's free Hobby plan restricts commercial use. A site promoting a dentist's practice is commercial, so it may need the Pro plan. Still to decide.
- Domain bought via Porkbun. Separate GitHub repo created, cloned with GitHub Desktop into `Documents/GitHub/`.
- Keep this site separate from Pratik's own projects: none of his analytics IDs, Supabase setup or 100 Days branding should leak in.

## Chat 2 — "Srishti Rathore doctor website" (13 Nov 2026)
- First version (Next.js, generic copy, no real photos, no reviews) was rejected as thin and unprofessional.
- Rebuilt as plain static HTML written straight into the repo folder.
- Real material gathered:
  - Photos: frame captures from a clinic Instagram reel (@dantchikitsak32) and @rathore_srishti, cropped into a portrait, consultation and treatment-planning shots, and two real before/after cases (discoloured front teeth, chipped/discoloured teeth).
  - 26 full written Google reviews, quoted verbatim with names.
  - Credentials from KiviHealth profile and a Forever Healthy article.
- Bilingual EN/HI as full parallel page sets (8 treatment pages + home, about, contact, treatments, 404), plus sitemap.xml, robots.txt, vercel.json.
- Palette history: navy/raspberry → brown/gold (rejected) → bottle green/pistachio (current).
- Rules that came out of the feedback are listed in CLAUDE.md (no brown, no text over photos, not AI-template looking, proper responsive behaviour, real content only).

## Chat 3 — Google reviews for Dant Chikitsak (13 Nov 2026)
- Pulled all 34 reviews from the listing. Digest below.
- Technique that worked: on the Google search page, click "View all Google reviews", then scroll the review panel's scrollable container via JavaScript repeatedly (set scrollTop to scrollHeight with short waits) to lazy-load all reviews, and click every "More" button to expand full text.

---

# Dant Chikitsak – Google reviews digest (snapshot 13 Nov 2026)

Link: https://www.google.com/search?q=dant+chikitsak+chandigarh#lrd=0x390ff1005210fd7d:0xb3876c10f4908a4c,1,,,,
Listing: Dant Chikitsak - Dental Clinic in New Chandigarh, Mullanpur Garibdass
Address: SCO-3, R-1 Market, DLF Hyde Park, Ericare Hospital, Mullanpur Garibdass, Punjab 140901 · Phone 078883 55173
Rating: 5.0 from 34 reviews (27 with text, 7 star-only). Owner replies to every review. Listing has no website yet.
Google's review tags: smooth treatment (5), pain-free treatment (3), caring approach (3), teeth whitening treatment (2).

## Themes
- Explains everything clearly and patiently before treatment (most common point)
- Pain-free / smooth RCT; called a top endodontist in the tricity
- Great with children (two parents: 5-year-old, young daughter's extraction)
- Preserves natural teeth; fillings blend in with teeth
- Clean, hygienic clinic; polite staff; on-time appointments; honest diagnosis and fair prices
- Follow-up support after treatment; flexible timing

## Treatments mentioned
RCT (incl. 4 teeth), fillings (incl. front teeth), scaling, teeth whitening, child extraction, impacted wisdom tooth extraction, cavity prevention advice.

## Best reviews for the website (paraphrased pointers; use the verbatim text from Google)
- Raghav Suppal: skilled, gentle, explains everything clearly before treatment
- Rita Sharma: RCT for 4 teeth, pain-free; support continued weeks later
- Shweta Singh: scaling for herself, then daughter's extraction; child didn't panic
- monika Anand: patient and gentle with her 5-year-old
- Pushpa: multiple fillings, can't tell fillings from teeth; doesn't rush
- Sanjna / Tushar Pathak: teeth whitening, noticeably brighter
- Amrinder Gill: honest diagnosis, reasonable prices
- Amogh Tiwari (Local Guide): impacted wisdom tooth, 10/10
- Sukhpreet Singh: top-notch endodontist in the tricity
- Dr. Vijay K. Bharti: RCT effective, clinic clean and well-managed

## Star-only reviewers (real patients who could be asked to add a line of text)
Kavya Khurana, Nidhi Bahl, Pushpa Devi, Jiya, bhawna kaur, Vanu Jain, Sandeep rana
