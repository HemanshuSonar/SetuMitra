# SetuMitra

**SetuMitra** ("bridge friend") is a Flask marketplace that connects street food vendors with wholesale suppliers. Vendors discover nearby wholesalers, compare prices, place multi-item orders, and track deliveries. Wholesalers manage inventory, fulfill orders, and monitor performance through an analytics dashboard. An integrated AI assistant (Google Gemini) surfaces quick market insights on product pages.

## Features

**Vendor**
- Registration with shop details, phone/pincode verification, and profile photo upload
- Category-based product discovery across wholesalers, with search, sort, and price filters
- Cart, multi-item checkout, saved payment methods (UPI / card), and digital receipts
- Order history with live status tracking (pending → processing → completed)
- Surplus food donation submissions

**Wholesaler**
- Registration with ID/license document upload and an admin approval workflow
- Product catalog management (add, edit, delete, stock-based status: In Stock / Low Stock / Out of Stock)
- Order management with status updates and customer reviews (with replies)
- Analytics dashboard: revenue, order volume, and active customer trends
- Trust score, response rate, and delivery rate performance metrics

**Platform**
- Admin console for reviewing and approving pending wholesaler applications
- AI-assisted product insights via `/api/ask-ai` (Google Gemini, mockable for tests)
- Session-based authentication for vendors, wholesalers, and admins
- Seeded demo data for local development and demoing

## Tech Stack

| Layer          | Technology                                              |
|----------------|------------------------------------------------------------|
| Backend        | Python 3.11+, Flask 2.3                                    |
| Database       | SQLite (raw `sqlite3`, hand-written schema in `app/db.py`)  |
| Frontend       | Server-rendered Jinja2 templates, Tailwind CSS (compiled, no CDN), Chart.js, Feather icons |
| AI integration | `google-generativeai` (Gemini)                              |
| Deployment     | Gunicorn / Vercel (`wsgi.py`)                                |

## Project Structure

```text
SetuMitra/
├── run.py                    # Local development entrypoint  →  python run.py
├── wsgi.py                   # Production / Vercel entrypoint
├── config.py                 # App configuration, loaded from environment / .env
├── requirements.txt
├── vendor_clubs.db           # SQLite database (auto-created on first run)
├── app/                      # Flask application package
│   ├── __init__.py           # App factory (create_app)
│   ├── db.py                 # Schema definition, seed/demo data, query helpers
│   ├── routes.py             # All route handlers
│   ├── templates/            # Jinja2 templates
│   └── static/                # CSS, JS, images, uploads
├── tests/                    # Test suite (see below)
├── scripts/                  # Maintenance and deployment-verification scripts
├── verification_helper.py    # Shared fixtures used by tests/ and scripts/
├── MANUAL_VERIFICATION.md    # Manual QA checklist (browser pass)
```

## Getting Started

### Prerequisites
- Python 3.11+
- pip

### Installation

```bash
git clone https://github.com/HemanshuSonar/SetuMitra
cd SetuMitra
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root:

```env
SECRET_KEY=replace-with-a-long-random-string
GEMINI_API_KEY=your-gemini-api-key
```

`SECRET_KEY` and `GEMINI_API_KEY` are read from the environment only — there are no
hardcoded defaults, so the app is safe to make public.

### Run locally

```bash
python run.py
```

The app starts at `http://localhost:5000` and initializes `vendor_clubs.db` automatically
on first run, seeding it with demo vendors, wholesalers, and products.

### Demo credentials

Created automatically by `db.init_db()` when the database is empty:

| Role       | Login        | Password      |
|------------|--------------|---------------|
| Vendor     | `9876543210` | `vendor123`   |
| Wholesaler | `9999999999` | `password123` |
| Admin      | `admin`      | `admin123`    |

## Testing

All test scripts live in `tests/` and run standalone (no pytest runner required):

```bash
python tests/test_user_flow.py       # 71 end-to-end checks: auth, cart, checkout,
                                      # product CRUD, order lifecycle, mocked AI flow
python tests/test_sync.py            # Wholesaler ↔ vendor data-sync integrity
python tests/test_categories.py      # Category listing and filtering
python tests/test_dashboard.py       # Vendor dashboard rendering
python tests/test_filter_api.py      # /api/filter-products
python tests/test_limit_api.py       # Result-limit handling on the filter API
python tests/simple_test.py          # Smoke test for the filter API
```

`test_user_flow.py` mocks the Gemini API by default. To exercise the real API:

```bash
VERIFY_LIVE_GEMINI=1 python tests/test_user_flow.py
```

## Maintenance & Deployment Scripts

Located in `scripts/`, run from the project root:

```bash
python scripts/data_integrity_check.py   # Schema, foreign keys, orphan records, file refs
python scripts/validate_mock_data.py     # Validates the verification fixture
python scripts/final_verification.py     # Vercel deployment preflight
python scripts/get_vendor_creds.py       # Print seeded demo credentials
```

The `fetch_*` and `generate_*` scripts were used to source and generate the demo
product imagery under `app/static/uploads/showcase` and are kept for reference.

## Manual QA

`MANUAL_VERIFICATION.md` has a browser checklist covering desktop (1440×900) and
mobile (390×844) viewports across the core vendor and wholesaler pages.

## License

Licensed under the MIT License — see [LICENSE](LICENSE) for details.
