# Smart Classroom

Smart Classroom is a Vite + React + Supabase app for live classroom sessions with:
- meeting creation/join flow
- student attention/emotion updates
- teacher realtime dashboard and monitoring

## Local Setup

1. Install dependencies:
   - `npm install`
2. Create env file:
   - copy `.env.example` to `.env`
   - fill Supabase values
3. Start dev server:
   - `npm run dev`

## Build & Validation

- Build production bundle: `npm run build`
- Run tests: `npm run test`
- Run lint: `npm run lint`

## Deployment Readiness Checklist

- [ ] `.env` is not committed
- [ ] `VITE_*` env vars contain only public values
- [ ] Supabase URL and anon key are set for target environment
- [ ] Production build passes (`npm run build`)
- [ ] Realtime meeting flow verified with 1 teacher + 1 student
- [ ] Browser camera/mic permissions tested

## Notes

- `VITE_*` variables are exposed to the browser bundle. Do not place server secrets in `VITE_*`.
