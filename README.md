## Running the Application

### Development Mode

For development, you can run both the Laravel backend and Vite frontend dev server simultaneously:

#### Option 1: Using Composer Script (Recommended)

```bash
composer run dev
```

This command runs:
- Laravel development server (port 8000)
- Queue worker
- Log viewer (Pail)
- Vite dev server (port 3000)

#### Option 2: Run Separately

**Terminal 1 - Laravel Backend:**
```bash
php artisan serve
```
Backend will be available at: `http://127.0.0.1:8000`

**Terminal 2 - Frontend Dev Server:**
```bash
npm run dev
```
Frontend will be available at: `http://localhost:3000`

The Vite dev server automatically proxies API requests to the Laravel backend.
