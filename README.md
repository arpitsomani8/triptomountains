# Jaipur to Kalpa road trip

Trip plan for 22 to 31 January 2027: day by day route, food, activities, a budget split and a packing checklist. Built with React, TypeScript and Vite.

## Run it

```bash
npm install
npm run dev
```

## Put it live on GitHub Pages

1. Create an empty GitHub repo, then run this in the folder:

   ```bash
   git init -b main
   git add .
   git commit -m "Trip page"
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```

2. Publish the page:

   ```bash
   npm install
   npm run deploy
   ```

3. In the repo, open **Settings > Pages**, choose **Deploy from a branch**, and pick `gh-pages` with `/ (root)`.

The page will be at `https://<username>.github.io/<repo>/`. Run `npm run deploy` again after any change.

## Change something

Every price, day, dish and activity is in `src/data.ts`.

Budget changes and checklist ticks made on the page are saved in each visitor's own browser. They are not shared. To change the numbers for everyone, edit `src/data.ts` and run `npm run deploy`.
