# prisma

# Prisma Command

## 1. `npx prisma migrate dev`
**What it does**
- Applies new schema changes to the database  
- Creates a migration file automatically  
- Updates your local database structure  

**When to use**
- After editing the Prisma schema (adding/removing fields, models, etc.)  
- For development environment only  

---

## 2. `npx prisma migrate reset`
**What it does**
- Drops your entire database  
- Recreates the database  
- Runs all migration files from the beginning  
- Automatically runs the seed script (if configured)

**When to use**
- When your database becomes messy or corrupted  
- When you want a fresh start  
- When you want clean test data  

> ⚠️ This deletes all existing data.

---

## 3. `npx prisma generate`
**What it does**
- Regenerates the Prisma Client  
- Updates code access to new schema changes  

**When to use**
- After modifying generators  
- After updating schema types without migration  
- If Prisma Client isn’t syncing properly  

---

## 4. `npx prisma db seed`
**What it does**
- Executes the seed script (`prisma/seed.ts` or `seed.js`)  
- Inserts initial or sample data into the database  

**When to use**
- After resetting the database  
- When adding default records such as an admin user  

---

## Summary

| Command | Purpose |
|--------|----------|
| `migrate dev` | Apply schema changes + create migration file |
| `migrate reset` | Recreate database → run all migrations + seed |
| `generate` | Regenerate Prisma Client |
| `db seed` | Insert initial data |
