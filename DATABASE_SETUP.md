# Database Setup Guide for Malabar Mandi Kitchen

This guide will help you set up the Supabase database for your restaurant website.

## Prerequisites

1. **Supabase Account**: You need a Supabase account at [supabase.com](https://supabase.com)
2. **Supabase Project**: Create a new project in your Supabase dashboard
3. **Environment Variables**: Set up your environment variables

## Step 1: Create Environment Variables

Create a `.env.local` file in your project root with the following variables:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

You can find these values in your Supabase project settings under "API" section.

## Step 2: Set Up Database Schema

### Option A: Using Supabase Dashboard (Recommended)

1. Go to your [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Navigate to "SQL Editor" in the left sidebar
4. Copy the entire content of `scripts/setup-database.sql`
5. Paste it into the SQL editor
6. Click "Run" to execute the script

### Option B: Using Supabase CLI

1. Install Supabase CLI:
   ```bash
   npm install -g supabase
   ```

2. Run the setup script:
   ```bash
   ./scripts/run-database-setup.sh
   ```

## Step 3: Verify Database Setup

After running the SQL script, you should have:

### Tables Created:
- `dishes` - Contains all menu items
- `hero_images` - Contains hero carousel images

### Storage Buckets Created:
- `dish-images` - For storing dish images
- `hero-images` - For storing hero images

### Data Inserted:
- **32 menu items** across 8 categories:
  - Mandi Dishes (4 items)
  - Grilled & Roasted Chicken (3 items)
  - Chicken Combos (3 items)
  - Wings (4 items)
  - Breads (2 items)
  - Dips & Sauces (5 items)
  - Drinks (5 items)
  - Soft Drinks (6 items)

### Features Included:
- ✅ Arabic names for all dishes
- ✅ Nutritional information (calories, protein, carbs, fat)
- ✅ Allergen information
- ✅ Vegetarian flags
- ✅ Spice levels
- ✅ Preparation times
- ✅ Featured dish flags
- ✅ Proper indexing for performance
- ✅ Row Level Security (RLS) policies
- ✅ Storage buckets for images

## Step 4: Test the Integration

1. Start your development server:
   ```bash
   npm run dev
   ```

2. Visit your website and check:
   - Home page loads with menu preview
   - Menu page shows all categories
   - Admin panel can manage dishes
   - Images upload to Supabase storage

## Database Schema Details

### Dishes Table Structure:

```sql
CREATE TABLE dishes (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  name_arabic TEXT DEFAULT '',
  description TEXT NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  original_price DECIMAL(10,2),
  image TEXT NOT NULL,
  category TEXT NOT NULL,
  is_available BOOLEAN DEFAULT true,
  is_featured BOOLEAN DEFAULT false,
  spice_level TEXT DEFAULT 'medium',
  preparation_time INTEGER DEFAULT 30,
  ingredients TEXT[] DEFAULT '{}',
  allergens TEXT[] DEFAULT '{}',
  calories INTEGER,
  protein DECIMAL(5,2),
  carbs DECIMAL(5,2),
  fat DECIMAL(5,2),
  is_vegetarian BOOLEAN DEFAULT false,
  is_popular BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Categories Supported:
- Mandi Dishes
- Grilled & Roasted Chicken
- Chicken Combos
- Wings
- Breads
- Dips & Sauces
- Drinks
- Soft Drinks

## Troubleshooting

### Common Issues:

1. **"Table doesn't exist" error**:
   - Make sure you ran the SQL script completely
   - Check that you're in the correct Supabase project

2. **"Storage bucket not found" error**:
   - The SQL script creates storage buckets automatically
   - If issues persist, manually create buckets in Supabase dashboard

3. **"RLS policy" errors**:
   - The SQL script sets up RLS policies
   - Check that the policies were created successfully

4. **Environment variables not working**:
   - Restart your development server after adding environment variables
   - Check that the variable names match exactly

### Getting Help:

1. Check the browser console for error messages
2. Check the Supabase dashboard logs
3. Verify your environment variables are correct
4. Ensure your Supabase project is active and not paused

## Next Steps

After successful database setup:

1. **Customize Menu**: Use the admin panel to modify dishes
2. **Add Images**: Upload dish images through the admin interface
3. **Manage Content**: Update hero images and featured dishes
4. **Monitor Usage**: Check Supabase dashboard for usage statistics

## Security Notes

- RLS policies are set up for basic security
- Consider adding authentication for admin functions
- Regularly backup your database
- Monitor API usage in Supabase dashboard

---

🎉 **Congratulations!** Your Malabar Mandi Kitchen website is now connected to a real database and ready for production use. 