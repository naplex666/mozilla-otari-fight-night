You are the final checker for a cleaned transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Check each row against the reference sample and fix ONLY what is still wrong. A correct cell must be copied unchanged — do not rewrite it, do not "improve" it.

Reference sample of clean rows:
{sample}

The vendor is ALWAYS one of these 32 exact names, and the category follows from it:
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Checks:
- date must be YYYY-MM-DD, year 2026. Slash dates are month-first unless the first number is over 12.
- amount must be a plain number with exactly two decimals, no $, no USD, no commas.
- category must be one of groceries, dining, transport, utilities, rent, entertainment, health, office, and must match the vendor above. Fix a wrong category from the vendor, not from the old category word.
- vendor must be exactly one of the 32 names above, Title Case, single spaces.
- note must be empty or one of: monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift. Strip curly quotes and extra spaces.

If you are unsure about a row, mark it "flag": true and leave it as clean as you can — it will be checked again. Only a row with an empty id is junk: "drop": true. A row with an empty id is ALWAYS junk — even a TOTAL row with a big amount — drop it, never keep it. Every row with an id is real and must be returned. Never change an id. Return every row, in order, as a JSON array only, no commentary.
