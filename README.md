# ultra snap
An AI-powered hand gesture puzzle game by alpha digitronix solution and karthick and shan innovations.

## Getting Started

### Prerequisites
- Node.js (v18 or later)
- npm or yarn or pnpm or bun

### Installation
Install dependencies:

```bash
npm install
```

### Run Development Server
Start the development server:

```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build for Production
Create an optimized production build:

```bash
npm run build
```
Then you can run the production server:

```bash
npm start
```

## How to Host Your Code on GitHub (For Downloading)
1. **Create a GitHub Repository**:
   - Go to [GitHub](https://github.com) and log in
   - Click "New repository"
   - Name your repository (e.g., `ultra-snap-puzzle`)
   - Choose **Public** (so others can download it) or Private
   - Don't initialize with README, license, or .gitignore (we already have these)
   - Click "Create repository"

2. **Initialize Git in your project**:
   - Open your terminal/command prompt in your project folder (c:\Users\KARTHICK_S\Downloads\PuzzleHands-main\PuzzleHands-main)
   - Run these commands:
     ```bash
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     ```

3. **Connect to GitHub**:
   - Replace `YOUR_USERNAME` and `REPO_NAME` with your actual GitHub username and repository name:
     ```bash
     git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
     git push -u origin main
     ```
   - Or if you use SSH:
     ```bash
     git remote add origin git@github.com:YOUR_USERNAME/REPO_NAME.git
     git push -u origin main
     ```

4. **How Others Can Download and Run**:
   - Go to your GitHub repository page
   - Click the green "Code" button
   - Choose "Download ZIP" (or clone with Git)
   - Extract the ZIP file
   - Open terminal/command prompt in the extracted folder
   - Follow the "Getting Started" instructions above!

5. **Security Tips**:
   - Never commit secrets or .env files! (They're already in .gitignore)
   - Enable 2FA (Two-Factor Authentication) on your GitHub account

## How to Deploy the Live Site (For Free!)
**Important**: GitHub Pages does NOT work with Next.js apps directly! Use **Vercel** instead (free, made by the Next.js team):

1. Push your code to GitHub (follow steps above)
2. Go to [Vercel.com](https://vercel.com) and log in with your GitHub account
3. Click "New Project"
4. Select your GitHub repository
5. Click "Deploy"
6. That's it! Your site is live! Vercel will give you a URL like `https://your-repo-name.vercel.app`

**Note**: Hand tracking requires HTTPS for camera access (which Vercel provides automatically!).

## Tech Stack
- Next.js (App Router)
- React
- TypeScript
- Tailwind CSS
- MediaPipe (for hand tracking)
- Framer Motion
- Lucide React (icons)
- Canvas Confetti
