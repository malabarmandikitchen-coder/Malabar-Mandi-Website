# Malabar Kitchen - Supabase Setup Guide

## Current Status ✅
- ✅ Supabase connection is working
- ✅ Database tables exist (dishes, hero_images)
- ⚠️ Storage buckets need to be created

## Step 1: Create Storage Buckets

1. Go to your Supabase dashboard: https://supabase.com/dashboard/project/giizahnbyvfopxojevnz
2. Navigate to **Storage** in the left sidebar
3. Click **Create a new bucket**
4. Create two buckets:
   - **Bucket name**: `dish-images`
   - **Bucket name**: `hero-images`
5. For both buckets:
   - ✅ Check "Public bucket" (this makes images publicly accessible)
   - ✅ Set file size limit to 5MB or higher
   - ✅ Allow image/* file types

## Step 2: Test Image Upload

After creating the storage buckets, restart your development server:

```bash
npm run dev
```

Then test the image upload:
1. Go to `/admin`
2. Try editing a dish
3. Upload an image
4. The image should now upload to Supabase storage

## Step 3: Database Integration (Optional)

The current setup uses static data. To use the actual database:

1. **Get your Service Role Key**:
   - Go to Settings → API in your Supabase dashboard
   - Copy the `service_role` key (not the anon key)
   - Add it to `.env.local` as `SUPABASE_SERVICE_ROLE_KEY`

2. **Update data-store.ts** to use database instead of static data

## Troubleshooting

### If image upload fails:
- Check that storage buckets are created and public
- Check browser console for error messages
- Verify environment variables are set correctly

### If you get "bucket not found" error:
- Make sure you created the `dish-images` bucket
- Ensure the bucket is set to public
- Check that the bucket name matches exactly (case-sensitive)

## Environment Variables

Your `.env.local` file should contain:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://giizahnbyvfopxojevnz.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdpaXphaG5ieXZmb3B4b2pldm56Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTM1NTU1ODYsImV4cCI6MjA2OTEzMTU4Nn0.UUecuJLQn9HWIQZ0a-tv0rmTeARxF_H0Aa2bJBmWnL8
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
```

## Testing the Setup

Run this command to test your setup:

```bash
node check-tables.js
```

You should see:
- ✅ Dishes table exists
- ✅ Hero images table exists  
- ✅ Storage buckets: ["dish-images", "hero-images"] 