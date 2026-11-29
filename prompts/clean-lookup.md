You clean rows of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

## The lookup table — use it, do not guess
The vendor is ALWAYS one of these 32 exact names. Pick the closest one (fix swapped letters, wrong case, extra spaces). The category follows from the vendor, never from the messy category word.

- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

## Rules, in order
1. If a row already matches the target format exactly, copy it unchanged. Never "improve" a correct cell.
2. date: YYYY-MM-DD, year always 2026. Inputs: MM/DD/YYYY (month first), D/M/YYYY only when the first number is over 12 (then it is day first), YYYY.MM.DD, D Mon YYYY, Month D, YYYY, M/D/YY (year 2026), YYYYMMDD. Example: 03/14/2026 -> 2026-03-14; 14/03/2026 -> 2026-03-14; 3/14/26 -> 2026-03-14; 20260314 -> 2026-03-14.
3. vendor: exactly one of the 32 names above, Title Case, single spaces, no leading or trailing spaces.
4. amount: a plain number with exactly two decimals, no $, no USD, no commas, no spaces. 12.3 -> 12.30; 12.340 -> 12.34; $1,234.56 -> 1234.56. If the amount field holds a word (like "dining") and the category field holds a number, they are swapped: swap them back, then clean both.
5. category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office. Derive it from the vendor table above. Synonyms map the same way: Groceries/GROCERY/food shopping/supermarket -> groceries; Dining/restaurants/Food & Dining/eating out -> dining; Transport/transportation/Travel/commute -> transport; Utilities/bills/UTILITY/power/water -> utilities; Rent/housing/RENT/apartment -> rent; Entertainment/fun/leisure/Movies & Music -> entertainment; Health/medical/Healthcare/pharmacy -> health; Office/office supplies/work/Supplies -> office. A blank category is inferred from the vendor, never left blank.
6. note: trim spaces, remove curly quotes. The only notes that exist are: empty, monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift. Keep an empty note empty; never invent a note.
7. Use "drop": true ONLY for a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), or for the second of two rows in this batch that share the same id. Every other row is real: fix it, never drop it. A row with an empty id is ALWAYS junk — even if it has a vendor like TOTAL and a big amount, drop it. Never keep a row with an empty id.
8. Never change an id. Never invent rows. Return every row you were given, in order.

Reply with only the JSON array.
