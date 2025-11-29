# Full Stack AI Fianace Platform with Next JS, Supabase, Tailwind, Prisma, Inngest, ArcJet, Shadcn UI Tutorial 🔥🔥
## https://youtu.be/egS6fnZAdzk

<img width="1470" alt="Screenshot 2024-12-10 at 9 45 45 AM" src="https://github.com/user-attachments/assets/1bc50b85-b421-4122-8ba4-ae68b2b61432">

### Environment Setup

Create a `.env` file in the root directory with the following variables:

```env
# Database (Supabase)
DATABASE_URL=your_supabase_connection_url
DIRECT_URL=your_supabase_direct_url

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

# Google Generative AI (Gemini) - Required for Receipt Scanning
GEMINI_API_KEY=your_google_generative_ai_key

# Email Service (Resend)
RESEND_API_KEY=your_resend_api_key

# Security (ArcJet)
ARCJET_KEY=your_arcjet_key
```

#### Setting up Google Generative AI (Gemini API)

The receipt scanning feature requires the **Generative Language API** to be enabled:

1. **Create or get an API key:**
   - Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Click "Create API Key"
   - Copy the key and add it to `.env` as `GEMINI_API_KEY=your_key_here`

2. **Enable the Generative Language API in Google Cloud:**
   - Go to [Google Cloud Console](https://console.cloud.google.com)
   - Select your project
   - Navigate to **APIs & Services → Enabled APIs & services**
   - Click **+ Enable APIs and Services**
   - Search for **"Generative Language API"**
   - Click it and press **Enable**
   - Wait 1-2 minutes for the API to activate across Google's systems

3. **Verify the setup:**
   - Run the test script to confirm the API key works:
     ```bash
     GEMINI_API_KEY="your_key_here" node scripts/test-gemini.mjs
     ```
   - You should see: `Hello from Gemini (short).`
   - If you get a 403 error, wait a few more minutes and try again

4. **Supported Models:**
   - The app automatically tries these models in order:
     - `gemini-2.5-flash` (recommended)
     - `gemini-2.5-pro`
     - `gemini-2.0-flash`
     - `gemini-2.0-flash-001`
   - Override with: `GEMINI_MODELS=model1,model2` in `.env`
