
# Trip Form Planner

A simple travel planner web app built with Next.js.  
- Search flights & hotels (Amadeus API).  
- Airline filters + best price per airline.  
- Fare class, baggage, refundability filters.  
- Preferred airline badge.  
- Copy share link, Export PDF, Save trips (Supabase).  
- EDC 2026 preset (HNL ⇄ LAS · May 13–20).

## Quick Deploy on Vercel
1. Create a GitHub repo, upload these files.  
2. Go to [Vercel](https://vercel.com), import the repo.  
3. Add env vars:  
   - `DATA_MODE` = `mock` (demo) or `live` (real prices)  
   - `AMADEUS_CLIENT_ID` and `AMADEUS_CLIENT_SECRET` for live mode  
   - (optional) `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`  
4. Deploy → get a live link.

## Demo Use
- Click **Use EDC 2026** to auto-fill HNL ⇄ LAS (May 13–20, 2026).  
- Pick airlines, cabin class, filters.  
- Click **Search**.  
- Share with **Copy Link** or Export as PDF.

---

## Release Notes
### v1.0
- Initial public release
- Flight/Hotel search with airline filters, best-price summary
- Fare class, baggage, refundability filters
- Preferred airline badge
- Share links + PDF export
- Supabase saved trips integration
- EDC 2026 preset
